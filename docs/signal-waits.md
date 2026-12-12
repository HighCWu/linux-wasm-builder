<!-- SPDX-License-Identifier: MIT -->

# 信号等待、部分 I/O 与回收边界

distro `26c0fab` 新增共享 `signal-waits.c`，经公开 SDK 编译，在原配置的双核
Linux 上运行。该测试提交没有修改内核、libc、执行 ABI 或 syscall 重启策略；
后续发现并修正的内核掩码问题见下文。

## 本轮断言

对 ppoll 和 pselect，分别安装普通 handler 和 SA_RESTART handler：

- 先阻塞 SIGUSR1，再排入一个确认 pending 的信号；等待时临时解除阻塞，必须
  调用 handler 并返回 EINTR，不能丢失唤醒或自动重试直到超时。
- 第二线程通过命令管道同步后向等待线程发信号，不使用 sleep 来假定已进入等待。
  信号可能先于或晚于等待注册到达；每轮只允许一个信号并等待发送确认。
- 两种交接各重复 16 轮，总计 128 次；检查 handler 次数、handler 执行时自身信号
  被阻塞、另一个 SIGUSR2 始终阻塞，以及返回后完整原始信号掩码恢复。
- 保持 SIGUSR1 阻塞时，真正的空集合定时等待必须超时，pending 信号不能被消费；
  超时不应明显提前，调用者 timespec 不能被 libc 包装器修改。
- 同一 pending 信号不能遮盖可读 fd；等待不消费管道字节，读出后零超时等待应为空。
  最后临时解阻塞，必须投递该信号并返回 EINTR。

ppoll/pselect 不属于由 SA_RESTART 自动重启的接口，所以这里即使启用该 flag，
也要求 EINTR。这不改变已有 pipe read 的 SA_RESTART 测试或各 syscall 的重启分类。

## 验证状态与边界

GCC/Clang 对该 fixture 的两项宿主检查通过；连同既有 time/thread-time fixture，
该提交时 `time-consumer-test.js` 共六项通过；新增 I/O fixture 后为下述八项。命令：

```console
node --test sources/distro/distro/sdk/time-consumer-test.js
```

测试程序按运行协议在 pass/fail 后驻留，宿主检查会在有界执行后终止它，并同时要求
确切末阶段文本和 pass 标记；仅观察超时不能算通过。宿主执行不证明 Wasm ABI。

新增公开 Actions 检查 `sdk-check-signal-waits-runtime` 和
`sdk-wasm64-check-signal-waits-runtime`，双位宽入口均使用两个 CPU。
浏览器共用同一 SDK 程序，严格用例名为
`runs SDK ppoll and pselect signal-mask handoff through Linux`，加入现有 wasm32/wasm64
runtime suite。固定 `26c0fab` 的四项检查均已实际运行失败，日志一致报告
`wait did not restore the exact original signal mask`：

- [Node wasm32](https://github.com/HighCWu/distro/actions/runs/38990752055)
- [Node wasm64](https://github.com/HighCWu/distro/actions/runs/38990750888)
- [Chromium wasm64](https://github.com/HighCWu/distro/actions/runs/38990753997)
- [Firefox wasm64](https://github.com/HighCWu/distro/actions/runs/38990752836)

根因在架构同步 handler：原实现保存 `current->blocked`，此时 ppoll/pselect 已安装
临时掩码；`signal_setup_done` 又会清除 restore_sigmask 标志，因此返回后遗失原掩码。
Linux `e81f9ad0e` 改为在该标志清除前复制 `*sigmask_to_save()`，与上游其他架构保存
信号帧返回掩码的选择一致。handler 执行期间仍使用临时掩码加 sa_mask/自身信号，
返回后再恢复等待之前的掩码；不改变 syscall 重启分类，也不放宽回归断言。
distro `de12442` 已接入该内核，公开
[源码预取](https://github.com/HighCWu/linux-wasm-builder/actions/runs/38993986456)
成功并提供固定 revision 的解包哈希。固定 `de12442` 的
[Node wasm32](https://github.com/HighCWu/distro/actions/runs/38994158070) 与
[Node wasm64](https://github.com/HighCWu/distro/actions/runs/38994163823) 已核对实际日志，
均输出完整末阶段文本和 pass 标记。
[Firefox wasm64](https://github.com/HighCWu/distro/actions/runs/38994159209) 已核对实际日志：
9 项通过，严格用例门禁确认零跳过、零重试。
[Chromium wasm64](https://github.com/HighCWu/distro/actions/runs/38994160445) 在源码下载阶段
遭遇 HTTP 429，未执行测试；不能声称其通过，也不是信号断言再次失败。

## 部分 I/O 与子进程回收

`e9b8308` 新增 MIT fixture `signal-io.c`，不修改内核或 libc：

- 对普通 handler 和 SA_RESTART handler，先由另一线程用 FIONREAD 确认管道已填满，
  再向写线程发送信号。没有读者腾出空间，信号必然发生在已经写入一段数据之后。
  单次 write 必须返回已提交字节数，不能返回 EINTR、丢失计数或重复重启写入。
- 读取可用前缀时，写端仍然打开，read 必须返回现有字节而不是等到请求长度或 EOF。
  逐字节核对后，由应用显式重试后缀；再次读回比较完整内容，空管道应先 EAGAIN，
  关闭写端后再得到 EOF，不能留下重复字节。
- callback clone 创建的子进程先阻塞在释放管道上；另一个线程逐次发送并确认信号，
  直到不带 SA_RESTART 的 waitpid 返回 EINTR。重试间的小延时仅用于节流，
  不以任何固定延时断言 waitpid 已注册等待。
- 子进程未退出时 WNOHANG 返回 0；释放后，两次 WNOWAIT 保留相同的退出状态 37。
  最后 waitpid 只回收一次，后续等待返回 ECHILD。

公开 SDK 提供双位宽 `signal-io-runtime` 检查；浏览器复用同一 SDK 产物，严格用例为
`runs SDK partial pipe I/O and interrupted child reaping through Linux`。
新 fixture 的 GCC/Clang 宿主检查通过；合并既有 time、thread-time、signal-waits，
宿主检查共 8 项通过。固定 `e9b8308` 的
[Node wasm64](https://github.com/HighCWu/distro/actions/runs/38995516047) 已因 Linux 源码下载
HTTP 429 失败，尚未编译/执行 I/O fixture，不能称为 I/O 语义失败。
[Node wasm32](https://github.com/HighCWu/distro/actions/runs/38995515156) 已成功，实际日志
包含完整末阶段和 pass 标记；这是 Wasm callback clone 路径的证据，不证明标准 fork。
固定旧版 `79bd2b3` 的
[Chromium wasm64](https://github.com/HighCWu/distro/actions/runs/38995392639) 和
[Firefox wasm64](https://github.com/HighCWu/distro/actions/runs/38995402802) 均核对为 9 项
通过，严格门禁确认零跳过、零重试；这些结果不覆盖新增 I/O fixture。

## sigsuspend 与 handler 专有掩码

distro `7968bc9` 将同一等待 fixture 扩至 sigsuspend：普通和 SA_RESTART handler
各验证 pending/并发两种交接，每种 16 轮，三接口的主交接共 192 次。
sigsuspend 必须调用 handler、返回 EINTR，并恢复等待前完整掩码；它没有 timeout
参数，丢失唤醒由外层 watchdog 判为失败，不假装具有内部超时。

三个接口还统一验证 handler 的 sa_mask：SIGTERM 在原等待掩码和临时掩码中均解除
阻塞，只由 sa_mask 在 handler 期间阻塞，返回后必须恢复为解除阻塞。
同时保留 SIGUSR1 自身阻塞、SIGUSR2 始终阻塞和完整原掩码比较。
超时、调用者 timespec 不变及可读 fd 检查仍只适用于 ppoll/pselect。

同一 SDK fixture 已同步双位宽 Node 和浏览器入口；浏览器严格用例名更新为
`runs SDK ppoll, pselect and sigsuspend signal-mask handoff through Linux`。
宿主 GCC/Clang 含新路径的整组 8 项通过。固定 `7968bc9` 的
[Node wasm32](https://github.com/HighCWu/distro/actions/runs/38996065062) 已核对完整末阶段
和 pass 标记；[Node wasm64](https://github.com/HighCWu/distro/actions/runs/38996000085)
因源码下载 HTTP 429 失败，未执行等待测试。固定该版本的新版 10 项浏览器套件中，
[Chromium wasm64](https://github.com/HighCWu/distro/actions/runs/38998537486) 同样在源码下载
HTTP 429 失败；[Firefox wasm64](https://github.com/HighCWu/distro/actions/runs/38998538592)
已核对 10 项通过，严格门禁确认零跳过、零重试，包含新增 sigsuspend/sa_mask 和部分 I/O
用例，但不包含后续 SA_RESTART waitpid 扩展。旧版本的 9 项浏览器通过不覆盖这些新增断言。
本轮没有修改内核/libc。

## SA_RESTART 子进程等待

distro `8cf8984` 在同一 I/O fixture 增加带 SA_RESTART 的 waitpid：

- 子进程保持阻塞，辅助线程逐个发送并确认 16 次 SIGUSR1 后才释放子进程退出。
  handler 仍检查自身/无关信号掩码，并执行嵌套 getpid。
- waitpid 不得向应用暴露 EINTR，必须得到子进程和退出状态 37；返回后检查信号掩码，
  再次等待必须 ECHILD。原不带 SA_RESTART 的 EINTR/WNOWAIT 检查保持独立。
- GCC/Clang 宿主检查还编译一个仅去掉该等待 SA_RESTART flag 的反向版本，要求命中
  指定失败断言且不得出现 pass；报告失败前释放、回收仍存活的子进程。
- 整组 8 项宿主检查通过，包含上述两路反向控制。固定 `8cf8984` 的
  [Node wasm32](https://github.com/HighCWu/distro/actions/runs/38998788161) 与
  [Node wasm64](https://github.com/HighCWu/distro/actions/runs/38998788993) 均已核对完整末阶段
  和 pass 标记；这两项目标运行不包含宿主反向控制。`7968bc9` 浏览器结果不覆盖这次扩展。

16 次交接增加命中阻塞等待的机会，但节流延时不证明任意一次信号的精确内核投递位置；
宿主反向控制也不替代 Wasm 的反向控制或对所有交错的证明。此提交只扩展 MIT 测试，
没有修改重启策略、内核、libc 或 ABI。

## futex 的信号重启分类

distro `889fb5a` 新增独立 MIT fixture `signal-futex.c`，使用原始 Linux futex syscall，而不是把 pthread
包装器的重试当作内核重启。分别对普通/SA_RESTART handler 验证有超时和无超时的等待：

- 无超时、不带 SA_RESTART 时必须返回 EINTR；带 SA_RESTART 时逐个确认 16 次信号后，
  由辅助线程执行 FUTEX_WAKE_PRIVATE，要求实际唤醒一名已排队等待者，等待返回成功。
  futex 值始终不变，不能用 EAGAIN 冒充重启成功。
- 带超时 FUTEX_WAIT 使用 restart_block 路径；有用户 handler 时，即使设置 SA_RESTART，
  也必须返回 EINTR。此分类来自当前 Linux `futex_wait` 和架构信号退出路径，不将它
  推广到所有 futex 操作或 futex_waitv。
- 各路径验证 handler 掩码及嵌套 syscall、等待返回后的掩码和原值、调用者 timeout
  未修改；再次 wake 返回 0，检查没有残留排队者。另有无信号的真实超时和 EAGAIN 检查。
- wasm32 的原始 futex 98 是 time32 接口；musl timespec 使用 time64，因此等待显式选择
  SYS_futex_time64，wasm64 使用 SYS_futex，不将两种时间结构误解释为同一布局。

共享 SDK 提供 `sdk-check-signal-futex-runtime` 和 `sdk-wasm64-check-signal-futex-runtime`，
均为双核；浏览器复用 SDK 产物，严格用例
`runs SDK futex signal restart and timed interruption through Linux` 将套件增至 11 项。
GCC/Clang 宿主检查包含新 fixture 共 10 项通过。固定 `889fb5a` 的
[Node wasm32](https://github.com/HighCWu/distro/actions/runs/39000999931) 已核对末阶段和 pass；
[Node wasm64](https://github.com/HighCWu/distro/actions/runs/39001001372) 与
[Chromium wasm64](https://github.com/HighCWu/distro/actions/runs/39001002596) 实际执行后失败于
`futex signal handler or unchanged word check failed`，Chromium 其余 10 项通过。
[Firefox wasm64](https://github.com/HighCWu/distro/actions/runs/39001004021) 则因源码下载
HTTP 429 未执行测试，不能将三种结果混为一谈。

审计发现 fixture 调用 musl 公开 `syscall()` 时传入了 int 变参，而实现读取六个 long；
wasm64 的 int/long 宽度不同，不能依赖原生寄存器 ABI 的隐式扩展。`73d0a65` 修正为固定参数
类型的包装，传入六个机器字宽变参，另加逐阶段和失败值诊断。修正后的宿主 10 项通过。
固定 `73d0a65` 的 [Node wasm32](https://github.com/HighCWu/distro/actions/runs/39002143068)
和 [Node wasm64](https://github.com/HighCWu/distro/actions/runs/39002143355) 已核对四种
restart/timed 组合、最终阶段与 pass；
[Chromium](https://github.com/HighCWu/distro/actions/runs/39002144450) 和
[Firefox](https://github.com/HighCWu/distro/actions/runs/39002145440) 均为 11 项通过，严格
检查无跳过、无重试。本次失败在修正测试调用方式后消失，没有修改内核/libc。
这些结果不声称验证了停止/继续导致的 restart_block deadline 保留、futex_waitv 的信号
重启、PI、robust owner death、取消协议或任意交错下的正确性。

### 基础 futex ABI 回归

`5a54912` 的基础 `futex.c` 同步修正六个机器字宽变参、wasm32 的 time64 等待入口，以及固定
32 位 futex 字。相对 FUTEX_WAIT 与私有/共享 FUTEX_WAITV 的超时改为 20 毫秒，并
检查至少经过 15 毫秒；原来的 1 纳秒相对等待不足以发现时间布局被解释为零超时。
保留 mismatch 的 EAGAIN、真实超时的 ETIMEDOUT 和 FUTEX_WAKE_OP 原子更新检查。
FUTEX_WAITV 使用其自身的 time64 绝对时间接口，不套用旧 futex 的 time32 入口。

`futex-abi-test.js` 用 GCC/Clang 编译期检查两份用例的每个原始 syscall 均传入六个
long 变参；反向控制将一个参数改回 int 或删除一个参数，必须编译失败。两份用例各用
GCC/Clang 检查共 4 项通过，原有时间/信号/pthread 宿主 10 项也通过。这是调用点
契约检查，不模拟 Wasm 内存、时间布局或内核执行。独立目标入口为
`sdk-check-futex-runtime` 和 `sdk-wasm64-check-futex-runtime`。
固定 `5a54912` 的 [Node wasm32](https://github.com/HighCWu/distro/actions/runs/39005583127)
和 [Node wasm64](https://github.com/HighCWu/distro/actions/runs/39005586443) 均已成功；日志
核实完整的 `futex ABI: ... verified` 阶段和 pass。`4db1fcc` 另将同一 SDK 产物接入
浏览器，增加 `runs SDK futex time64 waits, wake operations and waitv through Linux`，
与 robust mutex 一起把精确套件扩为 13 项。新版 Chromium/Firefox wasm64 均已通过，
实际日志各确认 13 项及零跳过、零重试；运行链接见 [robust mutex 记录](robust-mutex.md)。

后续 [robust mutex 回归](robust-mutex.md) 单独验证普通线程退出及 deferred cancellation
之后的 owner-dead 恢复，不把基础 futex 通过当作 robust list 或进程崩溃恢复的证据。

这些重复用例不是对任意并行交错的形式证明；有限超时允许把丢失唤醒暴露为失败，
并没有使无限等待的正确性自动成立。本轮没有验证内部多次重挂等待是否保留同一
deadline；新增 I/O/回收 fixture 也不证明异步 I/O 取消、副作用回滚、read 拷贝过程
中的信号交错或标准 fork。
后续按这些边界独立增加用例，不以一组等待测试代替完整 POSIX 信号语义。

## 系统调用与嵌套回调的入口状态

在 distro `67fdb79` 中，Worker 写入用户栈指针时复用指向内核内存的
`DataView`。内核缓冲区更换后重新建立视图。每次进入系统调用仍从当前用户实例读取
栈指针，并按用户内存范围和内核指针位宽校验。远端增长后若本地视图过短，先刷新视图，
再检查写入范围。执行新程序后，下一次采样使用新实例。

在 `cbac14f` 中，每个用户实例创建时绑定内核导出。指向同一内核的各入口共享嵌套深度。
每次进入仍保存当时的内核栈指针和执行阶段，读取线程指针时仍查询当前任务。
嵌套回调返回前先恢复执行阶段，再恢复中断状态。非局部跳转会恢复内核调用方的栈，
任务退出并交出 CPU 后不会再次调用内核执行恢复操作。这些改动不改变 syscall ABI。

在 `sources/distro/packages/kernel` 下运行
`node --test test/signal-stack.test.ts test/user-poll.test.ts`，可检查两个位宽的栈变化、
嵌套回调、异常退出以及检查点可见的入口状态。
双核 Linux 的真实回归分别使用上文的信号等待与部分 I/O 程序。
[Node 启动器][run] 收到程序的通过标记后仍须完成[关闭流程][stop]，
其中包括等待 `machine.closed`。
关闭失败会使检查失败。启动器没有单独打印关闭成功的标记。

2026-12-12 已核对下表中两个位宽的双核 Node 日志。每项均启动了 `/init`，
输出相应程序的验证结果和 `::vm-test::pass`，并且启动器正常结束。

| distro 版本 | 程序验证的行为 | 执行记录 |
| --- | --- | --- |
| `67fdb79` | ppoll、pselect、sigsuspend 的掩码切换、中断、超时和就绪 | [wasm32][wait32]、[wasm64][wait64] |
| `cbac14f` | I/O 部分完成、显式重试剩余数据、中断与重启、子进程只回收一次 | [wasm32][io32]、[wasm64][io64] |
| `2673064` | 信号取消、不可重启帧拒绝伪造状态、嵌套快照和 SA_RESTART 恢复读取 | [wasm32][ctx32]、[wasm64][ctx64] |

这些记录只覆盖对应提交和位宽。后续版本需独立验证。

[run]: https://github.com/HighCWu/distro/blob/cbac14fd8141ad4df88b22ca0f45e1623fdd3a9e/distro/vm-test/run-test.js
[stop]: https://github.com/HighCWu/distro/blob/cbac14fd8141ad4df88b22ca0f45e1623fdd3a9e/distro/vm-test/shutdown.js
[wait64]: https://github.com/HighCWu/distro/actions/runs/48967638401/job/150611052227
[wait32]: https://github.com/HighCWu/distro/actions/runs/48967632819/job/150611032252
[io64]: https://github.com/HighCWu/distro/actions/runs/48970534889/job/150620183898
[io32]: https://github.com/HighCWu/distro/actions/runs/48970528846/job/150620157899
[ctx32]: https://github.com/HighCWu/distro/actions/runs/48975808594/job/150637004065
[ctx64]: https://github.com/HighCWu/distro/actions/runs/48975814311/job/150636998199

### 普通系统调用如何进入内核

自 `7912e4d` 起，只有 `clone` 和 `clone3` 会准备进程复制或回调参数。
普通调用仍经过内核的通用入口、ptrace 和 seccomp 处理。执行新程序后的实例切换、
线程指针刷新和 Worker 检查点仍由原入口负责。

`2673064` 将用户内存读写、清零和当前栈指针的采样绑定到当前程序实例。
整个区间有效时，Worker 内部的 Wasm 模块直接在两段独立内存间复制。
部分越界、空用户指针、无法绑定或引擎缺少多内存支持时，原有处理负责复制有效前缀、
返回剩余长度或给出相应错误。执行新程序前先解除旧绑定。该模块不向应用导出内核内存。

`d52ce6e` 保留每次定时器检查和相对时间的 5 微秒舍入，改在 Wasm 内用 i64 加上时间原点。
`d9dba0e` 在 wasm64 普通调用中把七个机器字和结果留在入口实例中。
嵌套调用、两种克隆调用及不在 `0..INT_MAX` 范围的编号走原有路径。
异常跳转先清除入口占用标记，再传播原始异常。wasm32 保留原来的参数传递方式。

从 [d35960f](https://github.com/HighCWu/distro/commit/d35960ffb2995f2a6f71135ceb372e0ca0c73fa9)
起，未参加动态模块发布的 Worker 在 Wasm 内直接向内核返回检查点状态 0。
首次加入、替换成员和执行新程序时，当前 Worker 同步更新自己的成员令牌和检查条件。
持有令牌时即使接收队列暂时为空，也必须进入原来的接收器，保留并发发布、延迟处理
和阻止返回用户态的语义。退出成员组失败时继续执行原有错误处理。

[b39753e](https://github.com/HighCWu/distro/commit/b39753e74a56625f7abe818a5095dff4b7254b1d)
将 wasm64 普通系统调用的内核栈快照、执行阶段查询和正常恢复放在同一次 Wasm 调用内。
同一内核实例的其他入口仍能识别正在执行的系统调用。嵌套时继续保存和恢复 IRQ 状态。
信号跳转或引擎异常会恢复调用方的栈和执行阶段。任务已退出时只恢复栈，不再调用内核代码。
恢复本身抛错时不会重试。缺少对应内核导出的旧版本使用原有保护逻辑。
这些改动没有向用户程序增加导入或公开 API。

在 `b39753e` 上，Linux 7.1.5 的双 CPU wasm64 Node 检查已核对以下阶段。

- [信号上下文](https://github.com/HighCWu/distro/actions/runs/48986600827/job/150671515598)
  验证重启状态、嵌套信号和阻塞读取恢复。
- [严格 seccomp](https://github.com/HighCWu/distro/actions/runs/48986612426/job/150671540309)
  验证允许调用、禁止调用终止、父进程策略隔离和子进程回收。
- [进程复制与 exec](https://github.com/HighCWu/distro/actions/runs/48986606017/job/150671529954)
  验证复制和回调两种入口、TLS、映像替换、等待和拒绝不支持的复制后恢复。

三个程序均打印了 `::vm-test::pass`。[运行器][runner64]在退出前[等待机器关闭][stop64]，
清理失败会使检查失败。这些记录仅覆盖上述版本和环境。

[runner64]: https://github.com/HighCWu/distro/blob/b39753e74a56625f7abe818a5095dff4b7254b1d/distro/vm-test/run-test.js
[stop64]: https://github.com/HighCWu/distro/blob/b39753e74a56625f7abe818a5095dff4b7254b1d/distro/vm-test/shutdown.js

`d35960f` 的[单 CPU wasm32 检查](https://github.com/HighCWu/distro/actions/runs/48985915683/job/150669314409)
在 Node 上依次打印了 `WORKER_FIRST_THREAD_BLOCKED_BEFORE_DLOPEN`、
`WORKER_PUBLICATION_CTOR_JOIN_OK` 和 `::vm-test::pass`。已有线程阻塞时加载动态库，
构造函数唤醒并回收该线程。之后程序可以再创建并回收线程、加载并调用第二个库。
运行器完成了关闭检查。

在 `sources/distro/packages/kernel` 下可单独运行下列测试，检查内存边界、重入和异常恢复。

```sh
node --test test/user-access.test.ts test/kernel-worker-checkpoint.test.ts \
  test/worker-checkpoint.test.ts test/syscall-entry.test.ts \
  test/kernel-frame.test.ts test/signal-stack.test.ts
```

### 中断和定时器如何定位当前 CPU 的数据

Linux [889f578](https://github.com/HighCWu/linux/commit/889f578eb6046365b6e405e75b2f885f289fa289)
在启动时记录普通 `DEFINE_PER_CPU` 区段的原始范围和映射起点。
中断标志、待处理中断和定时器截止时间位于该区段。命中时只需计算一次区段内偏移，
再由 Linux 通用代码选择 CPU 并加上对应偏移。处理过程中没有缓存当前 CPU 编号。

初始化前、范围为空、结束地址回绕或与查找顺序更早的区段重叠时，保留原有逐段查找。
区段以外的指针也走原路径。中断处理、时钟采样和用户内存的访问规则保持不变。

[两种位宽的内核构建](https://github.com/HighCWu/linux/actions/runs/48995144415)已通过。
[源码校验](https://github.com/HighCWu/linux-wasm-builder/actions/runs/48996023623)先核对父版本哈希，
再计算新版本哈希。[distro 配方](https://github.com/HighCWu/distro/commit/30f79f68ac25e1fe11915a496e1aa5eb6cd7dc17)
固定了相同的提交和哈希。构建结果只说明内核可以编译，各运行环境单独验收。
