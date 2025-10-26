# riscv64 平台支持

<cite>
**本文档引用文件**  
- [board.rs](file://platform/riscv64/qemu-plic/board.rs)
- [board.rs](file://platform/riscv64/qemu-aia/board.rs)
- [board.rs](file://platform/riscv64/hifive-premier-p550/board.rs)
- [boot.txt](file://platform/riscv64/hifive-premier-p550/boot.txt)
- [native.txt](file://platform/riscv64/hifive-premier-p550/native.txt)
- [boot_zone1.sh](file://platform/riscv64/hifive-premier-p550/scripts/boot_zone1.sh)
- [Makefile](file://platform/riscv64/hifive-premier-p550/image/dts/Makefile)
- [Makefile](file://platform/riscv64/qemu-plic/image/dts/Makefile)
</cite>

## 目录
1. [引言](#引言)
2. [RISC-V平台启动流程概述](#risc-v平台启动流程概述)
3. [board.rs中的RISC-V硬件适配](#boardrs中的risc-v硬件适配)
4. [引导脚本boot.txt与native.txt的作用](#引导脚本boottxt与nativetxt的作用)
5. [QEMU启动脚本boot_zone1.sh的角色](#qemu启动脚本boot_zone1sh的角色)
6. [JSON配置中的HART ID绑定与设备指定](#json配置中的hart-id绑定与设备指定)
7. [设备树构建流程](#设备树构建流程)
8. [PLIC与AIA中断架构对比](#plic与aia中断架构对比)
9. [为HiFive Premier P550添加支持的步骤](#为hifive-premier-p550添加支持的步骤)
10. [结论](#结论)

## 引言
hvisor 是一个轻量级虚拟化监控器，支持多种架构，包括 RISC-V。本文档深入解析 hvisor 在 RISC-V 架构下的启动流程和硬件适配机制，重点介绍 `board.rs` 文件中对 PLIC 和 AIA 中断控制器的实现差异，以及如何通过配置文件和脚本完成虚拟机的启动与设备管理。

## RISC-V平台启动流程概述
hvisor 在 RISC-V 平台上的启动流程包括以下几个关键阶段：  
1. 系统上电后由固件（如 OpenSBI）加载 hvisor 镜像。  
2. hvisor 初始化 CPU、内存和中断控制器等核心组件。  
3. 加载根虚拟机（root zone）的设备树（DTB）和内核镜像。  
4. 启动根虚拟机并移交控制权。  
5. 通过用户空间脚本启动其他虚拟机区域（如 zone1）。

该流程依赖于平台特定的配置和脚本，确保硬件资源正确映射和初始化。

## board.rs中的RISC-V硬件适配

`board.rs` 文件是每个 RISC-V 平台的核心适配文件，定义了平台特定的常量和配置，如 CPU 数量、内存布局、中断控制器地址和虚拟机资源配置。

在 `qemu-plic` 和 `qemu-aia` 平台中，分别针对 PLIC 和 AIA 中断架构进行了适配。例如，`qemu-plic/board.rs` 定义了 `PLIC_BASE` 和 `BOARD_PLIC_INTERRUPTS_NUM`，而 `qemu-aia/board.rs` 则定义了 `APLIC_BASE` 和 `IMSIC_S_BASE`，以支持 AIA 的高级中断机制。

对于 `hifive-premier-p550` 平台，`board.rs` 文件还包含了特定外设的内存映射，如 `SIFIVE_CCACHE_BASE`（SiFive 缓存控制器）和多个 UART、MMC 设备的物理地址。此外，`ROOT_ZONE_IRQS` 明确指定了分配给根虚拟机的硬件中断号，如 SD 卡（0x51）和 UART0（0x64）。

**本节来源**  
- [platform/riscv64/qemu-plic/board.rs](file://platform/riscv64/qemu-plic/board.rs#L1-L109)
- [platform/riscv64/qemu-aia/board.rs](file://platform/riscv64/qemu-aia/board.rs#L1-L107)
- [platform/riscv64/hifive-premier-p550/board.rs](file://platform/riscv64/hifive-premier-p550/board.rs#L1-L165)

## 引导脚本boot.txt与nativetxt的作用

`boot.txt` 和 `native.txt` 是用于 U-Boot 环境下的引导脚本，定义了通过网络（TFTP）加载 hvisor 和内核镜像的步骤。

`boot.txt` 用于启动 hvisor 监控器，其主要步骤包括：
- 设置网络参数（IP 地址、服务器地址）。
- 使用 `tftpboot` 命令从 TFTP 服务器下载 hvisor 镜像、设备树和内核镜像到指定内存地址。
- 使用 `bootm` 命令启动 hvisor，传入设备树地址。

`native.txt` 则用于在无虚拟化环境下直接启动 Linux 内核，适用于调试和对比测试。

这些脚本使得在 HiFive Premier P550 开发板上无需烧写固件即可动态加载系统镜像，极大提升了开发效率。

**本节来源**  
- [platform/riscv64/hifive-premier-p550/boot.txt](file://platform/riscv64/hifive-premier-p550/boot.txt#L1-L11)
- [platform/riscv64/hifive-premier-p550/native.txt](file://platform/riscv64/hifive-premier-p550/native.txt#L1-L7)

## QEMU启动脚本boot_zone1sh的角色

`scripts/boot_zone1.sh` 脚本用于在 QEMU 模拟环境中启动 zone1 虚拟机。其主要功能包括：
- 加载 hvisor 内核模块（`insmod hvisor.ko`）。
- 挂载 proc 和 sysfs 文件系统以支持系统信息访问。
- 创建 pts 设备以支持终端交互。
- 使用 `nohup` 后台启动 virtio 虚拟机，并同步启动另一个 zone 虚拟机。
- 实时输出日志并启动交互式 shell。

该脚本封装了复杂的启动命令，简化了测试流程，并确保虚拟机环境的完整性。

**本节来源**  
- [platform/riscv64/hifive-premier-p550/scripts/boot_zone1.sh](file://platform/riscv64/hifive-premier-p550/scripts/boot_zone1.sh#L1-L10)

## JSON配置中的HART ID绑定与设备指定

在 `configs/` 目录下的 JSON 配置文件中，可以通过 `ROOT_ZONE_CPUS` 字段指定虚拟机绑定的 HART ID。例如，在 `hifive-premier-p550` 平台中，`ROOT_ZONE_CPUS` 设置为 `0x1`，表示仅使用 HART0。

内存区域通过 `ROOT_ZONE_MEMORY_REGIONS` 数组定义，每个条目包含物理起始地址、虚拟地址和大小，并标记为 RAM 或 IO 类型。virtio 设备通过 IO 内存区域映射，其物理地址在 `board.rs` 中预定义（如 `0x10001000`）。

这些配置在编译时被 hvisor 读取，用于构建虚拟机的地址空间和设备模型。

**本节来源**  
- [platform/riscv64/hifive-premier-p550/board.rs](file://platform/riscv64/hifive-premier-p550/board.rs#L38-L78)
- [platform/riscv64/qemu-plic/board.rs](file://platform/riscv64/qemu-plic/board.rs#L38-L78)

## 设备树构建流程

`image/dts/Makefile` 负责将 `.dts` 源文件编译为 `.dtb` 二进制设备树文件。其核心规则如下：
- 使用 `wildcard` 查找所有 `.dts` 文件。
- 将每个 `.dts` 文件通过 `dtc` 工具编译为 `.dtb`。
- `all` 目标生成所有设备树二进制文件。
- `clean` 目标用于清理生成的 `.dtb` 文件。

此流程在 `hifive-premier-p550` 和 `qemu-plic` 等平台中保持一致，确保设备树能够被正确集成到启动镜像中。

**本节来源**  
- [platform/riscv64/hifive-premier-p550/image/dts/Makefile](file://platform/riscv64/hifive-premier-p550/image/dts/Makefile#L1-L8)
- [platform/riscv64/qemu-plic/image/dts/Makefile](file://platform/riscv64/qemu-plic/image/dts/Makefile#L1-L8)

## PLIC与AIA中断架构对比

hvisor 通过 `qemu-plic` 和 `qemu-aia` 两个平台展示了对 RISC-V 不同中断架构的支持。

| 特性 | qemu-plic | qemu-aia |
|------|----------|---------|
| 中断控制器 | PLIC | AIA (APLIC + IMSIC) |
| 基地址 | `PLIC_BASE = 0xc000000` | `APLIC_BASE = 0xc000000`, `IMSIC_S_BASE = 0x2800_0000` |
| 支持特性 | 基本中断分发 | 支持虚拟中断、IPI 注入 |
| 配置结构 | `HvArchZoneConfig.plic_base` | 同时配置 `plic_base` 和 `aplic_base` |

尽管 `qemu-aia/board.rs` 中仍保留了 `plic_base` 字段，但实际使用的是 AIA 架构。这种设计体现了 hvisor 对多种中断模型的兼容性，允许在不同硬件平台上灵活切换。

**本节来源**  
- [platform/riscv64/qemu-plic/board.rs](file://platform/riscv64/qemu-plic/board.rs#L15-L20)
- [platform/riscv64/qemu-aia/board.rs](file://platform/riscv64/qemu-aia/board.rs#L15-L25)

## 为HiFive Premier P550添加支持的步骤

为新平台（如 HiFive Premier P550）添加支持需执行以下步骤：
1. 在 `platform/riscv64/` 下创建新目录 `hifive-premier-p550`。
2. 编写 `board.rs`，定义平台常量（CPU 数、内存布局、中断号等）。
3. 添加 `configs/` 目录并创建 JSON 配置文件（如 `zone1-linux.json`）。
4. 创建 `image/dts/` 目录和 `Makefile`，用于设备树编译。
5. 编写 `boot.txt` 和 `native.txt` 引导脚本。
6. 可选：添加 `scripts/` 目录和启动脚本（如 `boot_zone1.sh`）。
7. 在构建系统中注册新平台，确保能生成对应镜像。

完成上述步骤后，即可在 HiFive Premier P550 开发板上运行 hvisor。

**本节来源**  
- [platform/riscv64/hifive-premier-p550/board.rs](file://platform/riscv64/hifive-premier-p550/board.rs#L1-L165)
- [platform/riscv64/hifive-premier-p550/boot.txt](file://platform/riscv64/hifive-premier-p550/boot.txt#L1-L11)
- [platform/riscv64/hifive-premier-p550/native.txt](file://platform/riscv64/hifive-premier-p550/native.txt#L1-L7)
- [platform/riscv64/hifive-premier-p550/scripts/boot_zone1.sh](file://platform/riscv64/hifive-premier-p550/scripts/boot_zone1.sh#L1-L10)

## 结论
hvisor 通过模块化设计实现了对 RISC-V 架构的灵活支持，特别是在中断控制器（PLIC/AIA）、设备树构建和平台配置方面表现出高度可扩展性。通过对 `board.rs`、JSON 配置和脚本的合理组织，开发者可以快速为新硬件平台（如 HiFive Premier P550）添加支持，推动 RISC-V 生态的发展。