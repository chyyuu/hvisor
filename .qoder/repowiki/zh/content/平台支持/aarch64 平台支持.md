# aarch64 平台支持

<cite>
**本文档中引用的文件**
- [board.rs](file://platform/aarch64/rk3568/board.rs)
- [board.rs](file://platform/aarch64/qemu-gicv3/board.rs)
- [board.rs](file://platform/aarch64/qemu-gicv2/board.rs)
- [board.rs](file://platform/aarch64/imx8mp/board.rs)
- [virtio.json](file://platform/aarch64/rk3568/configs/virtio.json)
- [Makefile](file://platform/aarch64/rk3568/image/dts/Makefile)
- [gicv3/mod.rs](file://src/device/irqchip/gicv3/mod.rs)
- [pl011.rs](file://src/device/uart/pl011.rs)
- [mod.rs](file://src/platform/mod.rs)
</cite>

## 目录
1. [简介](#简介)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构概述](#架构概述)
5. [详细组件分析](#详细组件分析)
6. [依赖分析](#依赖分析)
7. [性能考虑](#性能考虑)
8. [故障排除指南](#故障排除指南)
9. [结论](#结论)

## 简介
本文档详细阐述了hvisor在aarch64架构下的硬件抽象机制，重点分析`board.rs`中`PlatformOps` trait的实现。文档涵盖CPU初始化、内存布局定义、中断控制器（GICv2/GICv3）配置、UART驱动绑定等核心操作，并对比QEMU模拟器与真实硬件（如rk3568、imx8mp）在实现上的差异。同时说明`configs/`目录中JSON文件如何定义虚拟机参数并与`board.rs`协同工作，解释设备树编译流程，并提供基于rk3568平台添加新板卡支持的实战案例。

## 项目结构
hvisor的aarch64平台支持通过模块化设计实现，每个目标平台拥有独立的目录，包含`board.rs`、`configs/`、`image/dts/Makefile`等关键文件。这种结构实现了硬件抽象层的解耦，便于扩展新的硬件平台。

```mermaid
graph TD
A[aarch64平台] --> B[qemu-gicv2]
A --> C[qemu-gicv3]
A --> D[rk3568]
A --> E[imx8mp]
A --> F[其他平台]
B --> G[board.rs]
B --> H[configs/]
B --> I[image/dts/Makefile]
C --> G
C --> H
C --> I
D --> G
D --> H
D --> I
E --> G
E --> H
E --> I
```

**图源**
- [platform/aarch64](file://platform/aarch64)

**本节源**
- [platform/aarch64](file://platform/aarch64)

## 核心组件
hvisor在aarch64平台的核心组件包括：`PlatformOps` trait实现（位于各平台`board.rs`中）、GIC中断控制器驱动（`src/device/irqchip/gicv2/`和`gicv3/`）、UART驱动（如`pl011.rs`）以及平台配置系统。这些组件共同构成了硬件抽象层，为虚拟机提供一致的硬件接口。

**本节源**
- [board.rs](file://platform/aarch64/rk3568/board.rs)
- [gicv3/mod.rs](file://src/device/irqchip/gicv3/mod.rs)
- [pl011.rs](file://src/device/uart/pl011.rs)

## 架构概述
hvisor的aarch64硬件抽象架构分为三层：底层为平台特定的`board.rs`实现，中层为通用设备驱动（如GIC、UART），上层为虚拟机配置系统。`board.rs`通过定义常量和结构体，将硬件细节暴露给上层，而驱动代码则利用这些信息进行初始化和配置。

```mermaid
graph TB
subgraph "硬件层"
CPU[CPU核心]
GIC[中断控制器]
UART[串口]
Memory[内存]
end
subgraph "hvisor层"
Board[board.rs]
Drivers[设备驱动]
Config[配置系统]
end
CPU --> Board
GIC --> Board
UART --> Board
Memory --> Board
Board --> Drivers
Drivers --> Config
```

**图源**
- [board.rs](file://platform/aarch64/rk3568/board.rs)
- [gicv3/mod.rs](file://src/device/irqchip/gicv3/mod.rs)

## 详细组件分析

### PlatformOps 实现分析
`board.rs`中的常量定义实现了对硬件的抽象，包括CPU初始化、内存布局、中断控制器配置等。

#### CPU 初始化与内存布局
`board.rs`通过`BOARD_NCPUS`、`BOARD_MPIDR_MAPPINGS`和`BOARD_PHYSMEM_LIST`常量定义了CPU核心数量、MPIDR映射关系和物理内存布局。内存布局必须按升序排列且地址对齐到2MB。

```mermaid
classDiagram
class BoardConstants {
+const BOARD_NAME : &str
+const BOARD_NCPUS : usize
+const BOARD_UART_BASE : u64
+static BOARD_MPIDR_MAPPINGS : [u64; BOARD_NCPUS]
+const BOARD_PHYSMEM_LIST : &[(u64, u64, MemoryType)]
}
```

**图源**
- [board.rs](file://platform/aarch64/rk3568/board.rs)

#### 中断控制器配置
GICv3的配置通过`ROOT_ARCH_ZONE_CONFIG`中的`Gicv3Config`结构体完成，包含Distributor (GICD)、Redistributor (GICR) 和 ITS (GITS) 的基地址和大小。

```mermaid
classDiagram
class Gicv3Config {
+gicd_base : usize
+gicd_size : usize
+gicr_base : usize
+gicr_size : usize
+gits_base : usize
+gits_size : usize
}
class RootArchConfig {
+is_aarch32 : u32
+gic_config : GicConfig
}
RootArchConfig --> Gicv3Config : "包含"
```

**图源**
- [board.rs](file://platform/aarch64/rk3568/board.rs)
- [gicv3/mod.rs](file://src/device/irqchip/gicv3/mod.rs)

### GICv2 与 GICv3 实现差异分析
QEMU模拟器和真实硬件在GIC实现上存在显著差异。

#### QEMU GICv2 配置
QEMU GICv2使用集中式配置，所有GIC组件地址连续，适用于简单模拟环境。

```mermaid
flowchart TD
A[开始] --> B[配置GICD 0x8000000]
B --> C[配置GICC 0x8010000]
C --> D[配置GICH 0x8030000]
D --> E[配置GICV 0x8040000]
E --> F[初始化完成]
```

**图源**
- [qemu-gicv2/board.rs](file://platform/aarch64/qemu-gicv2/board.rs)

#### QEMU GICv3 配置
QEMU GICv3引入了ITS支持，地址空间更大，Redistributor分布更广。

```mermaid
flowchart TD
A[开始] --> B[配置GICD 0x8000000]
B --> C[配置GICR 0x80a0000]
C --> D[配置GITS 0x8080000]
D --> E[初始化LPI属性]
E --> F[启动ITS]
F --> G[初始化完成]
```

**图源**
- [qemu-gicv3/board.rs](file://platform/aarch64/qemu-gicv3/board.rs)

#### 真实硬件 (rk3568) 配置
真实硬件如rk3568具有更复杂的内存映射，GIC组件分布在不同的内存区域。

```mermaid
flowchart TD
A[开始] --> B[配置GICD 0xfd400000]
B --> C[配置GICR 0xfd460000]
C --> D[GITS未启用]
D --> E[初始化完成]
```

**图源**
- [rk3568/board.rs](file://platform/aarch64/rk3568/board.rs)

### UART 驱动绑定
UART驱动通过`BOARD_UART_BASE`常量与硬件绑定，使用`pl011`驱动进行初始化和通信。

```mermaid
sequenceDiagram
participant Board as board.rs
participant UART as pl011.rs
participant Hardware as UART硬件
Board->>UART : 提供BOARD_UART_BASE
UART->>UART : 初始化寄存器
UART->>Hardware : 配置串口
Hardware-->>UART : 准备就绪
UART-->>Board : 初始化完成
```

**图源**
- [board.rs](file://platform/aarch64/rk3568/board.rs)
- [pl011.rs](file://src/device/uart/pl011.rs)

### 配置文件系统
`configs/`目录中的JSON文件定义了虚拟机的运行时配置，与`board.rs`中的硬件描述协同工作。

```mermaid
classDiagram
class VirtioConfig {
zones : Array
id : 1
memory_region : Array
devices : Array
type : "blk|console"
addr : u64
len : u64
irq : u32
img : String
status : "enable|disable"
}
class BoardConfig {
ROOT_ZONE_MEMORY_REGIONS : Array
ROOT_ZONE_IRQS : Array
ROOT_ARCH_ZONE_CONFIG : HvArchZoneConfig
}
VirtioConfig --> BoardConfig : "补充运行时配置"
BoardConfig --> VirtioConfig : "提供硬件基础"
```

**图源**
- [virtio.json](file://platform/aarch64/rk3568/configs/virtio.json)
- [board.rs](file://platform/aarch64/rk3568/board.rs)

### 设备树编译流程
`image/dts/Makefile`定义了设备树源文件到DTB的编译流程。

```mermaid
flowchart TD
A[*.dts文件] --> B[Makefile]
B --> C[dtc工具]
C --> D[*.dtb文件]
D --> E[集成到镜像]
subgraph Makefile流程
B1[all: $(DTB_FILES)]
B2[%.dtb: %.dts]
B3[dtc -I dts -O dtb $< -o $@]
end
B --> B1
B1 --> B2
B2 --> B3
B3 --> D
```

**图源**
- [Makefile](file://platform/aarch64/rk3568/image/dts/Makefile)

## 依赖分析
hvisor的aarch64平台支持依赖于清晰的模块化设计，各组件间依赖关系明确。

```mermaid
graph LR
A[board.rs] --> B[GIC驱动]
A --> C[UART驱动]
A --> D[内存管理]
B --> E[GICv3模块]
C --> F[pl011驱动]
D --> G[MMU子系统]
H[configs/*.json] --> A
I[Makefile] --> J[设备树编译]
J --> K[最终镜像]
```

**图源**
- [board.rs](file://platform/aarch64/rk3568/board.rs)
- [gicv3/mod.rs](file://src/device/irqchip/gicv3/mod.rs)
- [pl011.rs](file://src/device/uart/pl011.rs)

**本节源**
- [board.rs](file://platform/aarch64/rk3568/board.rs)
- [gicv3/mod.rs](file://src/device/irqchip/gicv3/mod.rs)
- [pl011.rs](file://src/device/uart/pl011.rs)

## 性能考虑
在aarch64平台实现中，性能优化主要体现在内存布局对齐、中断处理效率和设备I/O优化上。内存地址对齐到2MB边界有助于TLB效率，GICv3的LPI支持提高了大规模中断系统的性能。

## 故障排除指南
常见问题包括GIC地址配置错误、UART基地址不匹配、内存区域重叠等。调试时应首先检查`board.rs`中的常量定义是否与硬件手册一致，并验证设备树编译是否成功。

**本节源**
- [board.rs](file://platform/aarch64/rk3568/board.rs)
- [gicv3/mod.rs](file://src/device/irqchip/gicv3/mod.rs)

## 结论
hvisor通过`board.rs`中的常量定义实现了对aarch64平台的灵活支持，将硬件细节抽象为可配置的参数。GICv3的复杂配置流程在QEMU和真实硬件上有所不同，但通过统一的`Gicv3Config`结构体实现了接口一致性。配置文件系统与硬件抽象层的协同工作，使得虚拟机配置既灵活又可靠。