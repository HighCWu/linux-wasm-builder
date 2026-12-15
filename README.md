<!-- SPDX-License-Identifier: MIT -->

# linux-wasm-builder

`linux-wasm-builder` 是持续完善 Linux-on-WebAssembly 平台的集成、开发和可复现
构建仓库。项目覆盖 Linux `arch/wasm`、LLVM/Clang/LLD、musl、用户态发行版、
浏览器与 Node 宿主、设备和存储、测试、打包以及许可证合规。

项目的核心技术目标是持续提高 Linux 在 WebAssembly 上的完整性、兼容性、稳定性
和可维护性，而不是完成某一种内存技术。内核只是平台的一层；工具链、libc、发行版、
宿主集成、设备、测试和发布能力都属于长期建设范围。

项目希望提供与普通 Linux 平台一致的用户态开发体验：任何个人、社区或组织都可以
使用这里发布的内核、工具链、libc 和 SDK 开发、构建和发布软件，并依照自身代码及
所用依赖的许可证，选择开源、闭源或商业发行。平台遵循 Linux 的 syscall/UAPI 边界；
用户程序仅仅在本平台编译或运行，不会因此被要求采用 Linux 内核的 GPL 许可证。用户
仍须遵守其实际链接或分发的库和其他组件各自的许可证。

为维持这一与普通 Linux 相同的边界，用户程序通过稳定的 Linux UAPI 和版本化 Wasm
执行 ABI 与内核交互，不链接 Linux 内核实现代码。

> 本仓库的许可证设计旨在支持上述使用方式，但不是针对具体产品的法律意见。

## 项目方向

- 尽可能复用 Linux 通用子系统，只在 `arch/wasm` 和明确的宿主边界增加必要实现。
- 让普通 Linux 源码可由标准形状的 Clang/musl 工具链构建并运行。
- 同时支持浏览器和服务器 runtime，浏览器是首要产品环境。
- 持续补齐进程、线程、信号、时间、存储、网络、设备、调试和发行能力。
- 以可复现构建、上游友好改动、兼容性测试和清晰许可证边界作为长期约束。
- 用户程序只依赖稳定 Linux UAPI 和版本化 Wasm psABI，不依赖内核私有实现。

默认用户地址模型是direct linear memory：成功返回给应用的指针必须能由普通Wasm
load/store直接访问。内核不提供隐藏的softmmu；FEX、Box64等需要表示被模拟程序虚拟
地址空间的用户态软件，可在自身内部实现地址翻译。

当前默认构建已接入普通文件的NOMMU私有复制映射，应用继续调用标准`mmap()`。
固定ec78632的默认Python/Zstd/C runtime双位宽Node结果已核实，关闭/旧模块
对照继续复验；它不提供共享回写、按需分页或
硬件页保护，详见[文件映射就绪度](docs/file-mmap-readiness.md)。

```text
Linux application source
        │
        ▼
LLVM/Clang wasm-linux toolchain + musl
        │
        ▼
program.wasm
        │
        ▼
standard Linux syscall/UAPI boundary
        │
        ▼
CONFIG_MMU=n linux.wasm
  ├─ process / thread / signal / time
  ├─ VFS / block / storage / networking
  ├─ virtio / browser host integration
  └─ bounded direct user linear memory
```

## 文档

- [架构](docs/architecture.md)
- [当前基线](docs/baseline.md)
- [WebAssembly 特性采用策略](docs/wasm-features.md)
- [Direct linear-memory 契约](docs/direct-memory.md)
- [Direct mmap 性能基准](docs/mmap-benchmark.md)
- [路线图](docs/roadmap.md)
- [C/C++ SDK运行验证](docs/sdk-runtime.md)
- [纯 Python 应用构建与交付](docs/python-applications.md)
- [Python、Git、SQLite 与浏览器持久化工作区](docs/python-git-workspace.md)
- [许可证与发行政策](docs/licensing.md)
- [贡献指南](CONTRIBUTING.md)

## 源码组成

本仓库将以 submodule 固定以下 fork。正式构建以 `distro` 中记录并发布到 GitHub 的
精确 commit pin 为准；主仓库的 submodule 指针应与这些 pin 保持一致。开发者在多个
组件尚未推送时，可以使用显式的本地源码 override，但它不是发布构建的必要条件。

```text
sources/
├── distro/          wasys-dev/distro:main
├── linux/           wasys-dev/linux:wasm
├── llvm-project/    wasys-dev/llvm-project:wasm-linux
└── musl/            wasys-dev/musl:master
```

这些submodule、构建脚本和测试已经纳入仓库；`scripts/check_repository.py`会检查gitlink、
远端、分支和Nix source pin是否一致。

## 轻量宿主回归

无需构建Linux、LLVM或安装完整工作区依赖，可用Node 24或更新版本运行内核宿主测试：

```sh
npx --yes --package=typescript@5.9.3 -c 'bash scripts/check_kernel_host.sh'
```

脚本在独立临时目录编译小型bytes库并运行全部kernel宿主测试，退出时清理临时目录，
不写入源码目录的node_modules或dist。已有编译器时也可设置KERNEL_HOST_TSC后直接
运行脚本。此流程已接入轻量CI，覆盖JavaScript宿主、设备和Wasm接口，不替代完整
源码类型检查、Linux启动或Chromium/Firefox用户态运行验证。

## 当前状态

可运行 `python3 -B scripts/source_manifest.py` 导出当前提交固定的源码仓库和 commit，
或用 `--revision COMMIT` 指定已有提交。该命令读取 Git 对象，不需要初始化 Linux、
LLVM 等子模块，也不会把未提交修改混入清单。它只是源码 pin 的溯源记录，不是
二进制 SBOM、完整传递依赖清单或 GPL 对应源码包；正式构建来源仍须通过
`scripts/check_repository.py` 校验与 distro 的 pin 一致。

基线构建成功后会上传保留 7 天的 `baseline-provenance-COMMIT` artifact，包含上述
源码清单、distro 的 `flake.lock` 和 `nix build --json` 输出（derivation 与产物路径）。
它用于关联一次 CI 构建与源码，不包含二进制、完整对应源码或运行验证结论；记录的
Nix store 路径也不保证在另一台机器或任务结束后仍可下载。此上传路径尚待后续基线
构建实际验证，不会因此重启正在运行的定向检查。

项目已经建立可复现基线和跨组件测试矩阵。wasm32仍是默认profile；实验性wasm64路径
已经在Node 24、Chromium和Firefox中执行最小musl用户程序，下一步继续扩大线程、TLS、
信号、映射、SDK和真实软件包覆盖。各子系统按路线图独立推进，不能从单项smoke测试
推定整个平台已经完成。

`docs/direct-memory.md`规定当前地址模型及失败边界；尚未通过实现和测试的映射能力
不能被视为已支持。

默认内核的定时器与等待接口验证见[时间ABI回归](docs/time-abi.md)；各用例的通过
范围和未覆盖行为分别记录，不从单项结果推定完整POSIX支持。
