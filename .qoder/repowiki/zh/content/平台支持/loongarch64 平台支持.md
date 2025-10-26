# loongarch64 平台支持

<cite>
**本文档引用的文件**
- [board.rs](file://platform/loongarch64/ls3a5000/board.rs)
- [board.rs](file://platform/loongarch64/ls3a6000/board.rs)
- [irq.h](file://platform/loongarch64/ls3a5000/image/dts/include/irq.h)
- [irq.h](file://platform/loongarch64/ls3a6000/image/dts/include/irq.h)
- [Makefile](file://platform/loongarch64/ls3a5000/image/dts/Makefile)
- [Makefile](file://platform/loongarch64/ls3a6000/image/dts/Makefile)
- [zone1-linux.json](file://platform/loongarch64/ls3a5000/configs/zone1-linux.json)
- [zone2-linux.json](file://platform/loongarch64/ls3a5000/configs/zone2-linux.json)
- [zone3-linux.json](file://platform/loongarch64/ls3a5000/configs/zone3-linux.json)
- [chip.rs](file://src/device/irqchip/ls7a2000/chip.rs)
- [mod.rs](file://src/device/irqchip/ls7a2000/mod.rs)
</cite>

## 目录
1. [引言](#引言)
2. [平台适配概述](#平台适配概述)
3. [PlatformOps 特性实现](#platformops-特性实现)
4. [CPU 初始化与内存配置](#cpu-初始化与内存配置)
5. [中断控制器集成](#中断控制器集成)
6. [设备树构建流程](#设备树构建流程)
7. [多虚拟机部署配置](#多虚拟机部署配置)
8. [系统启动流程](#系统启动流程)
9. [常见问题调试](#常见问题调试)
10. [结论](#结论)

## 引言
hvisor 是一个轻量级的虚拟化监控程序，旨在为多种处理器架构提供高效的虚拟化支持。本文档系统性地介绍了 hvisor 对龙芯架构（loongarch64）的适配方案，重点分析了 LS3A5000/LS3A6000 处理器的硬件资源管理、中断处理机制以及多虚拟机部署的实现细节。通过深入剖析 `board.rs` 中 `PlatformOps` trait 的实现，`irq.h` 头文件的作用，以及 `configs/` 目录下的配置文件设计，本文为开发者提供了在龙芯平台上部署和调试 hvisor 的权威指南。

## 平台适配概述
hvisor 通过模块化设计支持多种处理器架构，其中 loongarch64 平台的适配主要集中在 `platform/loongarch64` 目录下。该目录包含了针对 LS3A5000 和 LS3A6000 处理器的具体实现，每个子目录都包含 `board.rs` 文件，用于定义平台特定的操作和配置。这些配置涵盖了 CPU 初始化、内存映射、中断控制器集成等关键功能，确保 hvisor 能够正确地管理和调度龙芯平台上的硬件资源。

**本节来源**
- [board.rs](file://platform/loongarch64/ls3a5000/board.rs#L1-L217)
- [board.rs](file://platform/loongarch64/ls3a6000/board.rs#L1-L217)

## PlatformOps 特性实现
`PlatformOps` trait 是 hvisor 中用于定义平台特定操作的核心接口。在 `board.rs` 文件中，该 trait 的实现详细描述了如何针对 LS3A5000/LS3A6000 处理器进行初始化和配置。具体实现包括设置 CPU 数量、定义根区域的设备树地址、内核加载地址、入口点以及 CPU 分配等。此外，还定义了内存区域、中断、PCI 配置等关键参数，确保虚拟机能够正确访问和使用硬件资源。

```mermaid
classDiagram
class PlatformOps {
+BOARD_NAME : &str
+BOARD_NCPUS : usize
+ROOT_ZONE_DTB_ADDR : u64
+ROOT_ZONE_KERNEL_ADDR : u64
+ROOT_ZONE_ENTRY : u64
+ROOT_ZONE_CPUS : u64
+ROOT_ZONE_NAME : &str
+ROOT_ZONE_MEMORY_REGIONS : &[HvConfigMemoryRegion]
+ROOT_ZONE_IRQS : [u32; 0]
+ROOT_ARCH_ZONE_CONFIG : HvArchZoneConfig
+ROOT_ZONE_IVC_CONFIG : [HvIvcConfig; 0]
+ROOT_PCI_CONFIG : HvPciConfig
+ROOT_PCI_DEVS : [u64; 26]
}
```

**图表来源**
- [board.rs](file://platform/loongarch64/ls3a5000/board.rs#L1-L217)
- [board.rs](file://platform/loongarch64/ls3a6000/board.rs#L1-L217)

**本节来源**
- [board.rs](file://platform/loongarch64/ls3a5000/board.rs#L1-L217)
- [board.rs](file://platform/loongarch64/ls3a6000/board.rs#L1-L217)

## CPU 初始化与内存配置
在 `board.rs` 文件中，`PlatformOps` trait 的实现详细描述了 CPU 初始化序列和内存控制器配置。对于 LS3A5000/LS3A6000 处理器，`BOARD_NCPUS` 常量定义了 CPU 的数量，而 `ROOT_ZONE_CPUS` 则指定了根区域使用的 CPU。内存配置通过 `ROOT_ZONE_MEMORY_REGIONS` 数组定义，该数组包含了多个 `HvConfigMemoryRegion` 结构体，每个结构体描述了一个内存区域的类型、物理起始地址、虚拟起始地址和大小。这些配置确保了虚拟机能够正确地访问和使用内存资源。

**本节来源**
- [board.rs](file://platform/loongarch64/ls3a5000/board.rs#L1-L217)
- [board.rs](file://platform/loongarch64/ls3a6000/board.rs#L1-L217)

## 中断控制器集成
hvisor 通过 `device/irqchip/ls7a2000` 模块实现了对龙芯自定义中断控制器 ls7a2000 的集成。该模块包含 `chip.rs` 和 `mod.rs` 两个文件，其中 `chip.rs` 定义了中断控制器的寄存器结构和操作函数，而 `mod.rs` 则提供了中断控制器的初始化和管理接口。通过这些实现，hvisor 能够正确地处理和分发来自硬件设备的中断请求，确保虚拟机能够及时响应外部事件。

```mermaid
sequenceDiagram
participant 硬件设备
participant 中断控制器
participant hvisor
participant 虚拟机
硬件设备->>中断控制器 : 发送中断请求
中断控制器->>hvisor : 通知中断发生
hvisor->>虚拟机 : 注入中断
虚拟机->>hvisor : 处理中断
hvisor->>中断控制器 : 清除中断状态
```

**图表来源**
- [chip.rs](file://src/device/irqchip/ls7a2000/chip.rs#L1-L1094)
- [mod.rs](file://src/device/irqchip/ls7a2000/mod.rs#L1-L198)

**本节来源**
- [chip.rs](file://src/device/irqchip/ls7a2000/chip.rs#L1-L1094)
- [mod.rs](file://src/device/irqchip/ls7a2000/mod.rs#L1-L198)

## 设备树构建流程
设备树（Device Tree）是描述硬件配置的重要数据结构，hvisor 通过 `image/dts/Makefile` 文件中的构建规则来生成设备树二进制文件（DTB）。该 Makefile 使用 `cpp` 预处理器处理包含的头文件，然后使用 `dtc` 工具将预处理后的 `.dts` 文件编译成 `.dtb` 文件。`irq.h` 头文件在这一过程中起到了关键作用，它定义了平台特定的中断号，确保设备树能够正确地描述中断控制器的配置。

```mermaid
flowchart TD
A[.dts 文件] --> B[预处理]
B --> C[.dts.1 文件]
C --> D[编译]
D --> E[.dtb 文件]
```

**图表来源**
- [Makefile](file://platform/loongarch64/ls3a5000/image/dts/Makefile#L1-L14)
- [Makefile](file://platform/loongarch64/ls3a6000/image/dts/Makefile#L1-L14)
- [irq.h](file://platform/loongarch64/ls3a5000/image/dts/include/irq.h#L1-L21)
- [irq.h](file://platform/loongarch64/ls3a6000/image/dts/include/irq.h#L1-L21)

**本节来源**
- [Makefile](file://platform/loongarch64/ls3a5000/image/dts/Makefile#L1-L14)
- [Makefile](file://platform/loongarch64/ls3a6000/image/dts/Makefile#L1-L14)
- [irq.h](file://platform/loongarch64/ls3a5000/image/dts/include/irq.h#L1-L21)
- [irq.h](file://platform/loongarch64/ls3a6000/image/dts/include/irq.h#L1-L21)

## 多虚拟机部署配置
hvisor 通过 `configs/` 目录下的 JSON 配置文件实现了复杂的多虚拟机部署。每个配置文件（如 `zone1-linux.json`、`zone2-linux.json` 和 `zone3-linux.json`）定义了一个虚拟机的配置，包括 CPU 分配、内存区域、中断、PCI 设备等。这些配置文件允许用户灵活地定义每个虚拟机的资源需求，从而实现高效的资源管理和调度。

```mermaid
erDiagram
ZONE1 ||--o{ MEMORY_REGION : 包含
ZONE1 ||--o{ INTERRUPT : 包含
ZONE1 ||--o{ PCI_DEVICE : 包含
ZONE2 ||--o{ MEMORY_REGION : 包含
ZONE2 ||--o{ INTERRUPT : 包含
ZONE2 ||--o{ PCI_DEVICE : 包含
ZONE3 ||--o{ MEMORY_REGION : 包含
ZONE3 ||--o{ INTERRUPT : 包含
ZONE3 ||--o{ PCI_DEVICE : 包含
```

**图表来源**
- [zone1-linux.json](file://platform/loongarch64/ls3a5000/configs/zone1-linux.json#L1-L129)
- [zone2-linux.json](file://platform/loongarch64/ls3a5000/configs/zone2-linux.json#L1-L117)
- [zone3-linux.json](file://platform/loongarch64/ls3a5000/configs/zone3-linux.json#L1-L117)

**本节来源**
- [zone1-linux.json](file://platform/loongarch64/ls3a5000/configs/zone1-linux.json#L1-L129)
- [zone2-linux.json](file://platform/loongarch64/ls3a5000/configs/zone2-linux.json#L1-L117)
- [zone3-linux.json](file://platform/loongarch64/ls3a5000/configs/zone3-linux.json#L1-L117)

## 系统启动流程
从硬件资源注册到虚拟机启动的完整流程包括以下几个步骤：首先，hvisor 初始化 CPU 和内存控制器，设置中断控制器，并加载设备树。然后，根据配置文件创建虚拟机实例，分配 CPU 和内存资源，并配置 PCI 设备。最后，启动虚拟机，加载内核和设备树，进入操作系统。这一流程确保了虚拟机能够正确地初始化并运行。

```mermaid
sequenceDiagram
participant hvisor
participant 虚拟机
participant 硬件
hvisor->>硬件 : 初始化 CPU 和内存
hvisor->>硬件 : 配置中断控制器
hvisor->>硬件 : 加载设备树
hvisor->>虚拟机 : 创建实例
hvisor->>虚拟机 : 分配资源
hvisor->>虚拟机 : 启动
虚拟机->>hvisor : 加载内核
虚拟机->>hvisor : 进入操作系统
```

**图表来源**
- [board.rs](file://platform/loongarch64/ls3a5000/board.rs#L1-L217)
- [chip.rs](file://src/device/irqchip/ls7a2000/chip.rs#L1-L1094)
- [mod.rs](file://src/device/irqchip/ls7a2000/mod.rs#L1-L198)

**本节来源**
- [board.rs](file://platform/loongarch64/ls3a5000/board.rs#L1-L217)
- [chip.rs](file://src/device/irqchip/ls7a2000/chip.rs#L1-L1094)
- [mod.rs](file://src/device/irqchip/ls7a2000/mod.rs#L1-L198)

## 常见问题调试
在启动过程中，常见的问题包括中断初始化失败和内存映射错误。对于中断初始化失败，可以通过检查 `chip.rs` 中的中断控制器寄存器状态来诊断问题。对于内存映射错误，可以检查 `board.rs` 中的内存区域配置是否正确。此外，使用 `print_chip_info` 函数可以输出芯片信息，帮助定位问题。

**本节来源**
- [chip.rs](file://src/device/irqchip/ls7a2000/chip.rs#L1-L1094)
- [board.rs](file://platform/loongarch64/ls3a5000/board.rs#L1-L217)

## 结论
本文档系统性地介绍了 hvisor 对龙芯架构的适配方案，详细描述了 `board.rs` 中 `PlatformOps` trait 的实现细节，特别是针对 LS3A5000/LS3A6000 处理器的 CPU 初始化序列、内存控制器配置和自定义中断控制器（ls7a2000）的集成方法。通过分析 `irq.h` 头文件和 `image/dts/Makefile`，以及 `configs/` 目录中的多区域配置文件，本文为开发者提供了在龙芯平台上实现复杂多虚拟机部署的完整指南。希望本文档能够帮助开发者更好地理解和使用 hvisor 在龙芯平台上的功能。