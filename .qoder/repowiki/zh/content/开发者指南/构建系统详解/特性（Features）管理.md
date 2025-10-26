# 特性（Features）管理

<cite>
**本文档中引用的文件**  
- [Cargo.toml](file://Cargo.toml)
- [src/device/irqchip/mod.rs](file://src/device/irqchip/mod.rs)
- [src/device/irqchip/gicv2/mod.rs](file://src/device/irqchip/gicv2/mod.rs)
- [src/device/irqchip/gicv3/mod.rs](file://src/device/irqchip/gicv3/mod.rs)
- [src/pci/mod.rs](file://src/pci/mod.rs)
- [src/main.rs](file://src/main.rs)
</cite>

## 目录
1. [特性系统概述](#特性系统概述)
2. [关键特性声明与架构支持](#关键特性声明与架构支持)
3. [中断控制器特性：GICv2与GICv3](#中断控制器特性gicv2与gicv3)
4. [PCI与IOMMU特性](#pci与iommu特性)
5. [特性依赖与互斥关系](#特性依赖与互斥关系)
6. [特性对API与数据结构的影响](#特性对api与数据结构的影响)
7. [构建命令与二进制影响](#构建命令与二进制影响)

## 特性系统概述

hvisor项目通过`Cargo.toml`中的`[features]`字段定义了一套灵活的条件编译机制，允许根据目标平台和功能需求启用或禁用特定模块。该特性系统基于Rust的`#[cfg(feature = "...")]`语法，实现了代码的模块化与可配置性。每个特性对应一组可选功能，如中断控制器、PCI支持、IOMMU等，开发者可通过构建命令选择启用的特性，从而生成针对特定硬件平台优化的Hypervisor镜像。

**本节来源**  
- [Cargo.toml](file://Cargo.toml#L20-L90)

## 关键特性声明与架构支持

在`Cargo.toml`中，特性被按架构和功能分类声明。通用特性包括`iommu`和`pci`，分别支持IOMMU和PCI设备管理。针对`aarch64`架构，定义了`gicv2`、`gicv3`、`pl011`、`xuartps`等中断和UART驱动特性。`riscv64`架构支持`plic`、`aia`等中断控制器，而`loongarch64`和`x86_64`架构也有各自对应的特性。这种分层设计确保了代码的可移植性和平台专用功能的精确控制。

**本节来源**  
- [Cargo.toml](file://Cargo.toml#L20-L90)

## 中断控制器特性：GICv2与GICv3

### GICv2特性启用机制

当启用`gicv2`特性时，编译器会包含`src/device/irqchip/gicv2`模块。在`src/device/irqchip/mod.rs`中，通过`#[cfg(all(feature = "gicv2", target_arch = "aarch64"))]`条件编译指令，将`gicv2`模块及其公共接口（如`primary_init_early`、`percpu_init`）暴露给外部使用。`gicv2`模块的初始化流程包括GIC Distributor（GICD）、GIC CPU Interface（GICC）、GIC Hypervisor Interface（GICH）和GIC Virtual CPU Interface（GICV）的配置与启动。

```mermaid
flowchart TD
Start([GICv2初始化]) --> PrimaryEarly["primary_init_early"]
PrimaryEarly --> GICDInit["gicd_init: 初始化GICD"]
PrimaryEarly --> GICCInit["gicc_init: 初始化GICC"]
PrimaryEarly --> GICHInit["gich_init: 初始化GICH"]
PrimaryEarly --> GICVInit["gicv_init: 初始化GICV"]
PrimaryEarly --> PENDING_VIRQS["初始化PENDING_VIRQS"]
PrimaryEarly --> InfoLogs["输出基地址信息"]
PrimaryEarly --> End([初始化完成])
```

**图示来源**  
- [src/device/irqchip/gicv2/mod.rs](file://src/device/irqchip/gicv2/mod.rs#L50-L100)
- [src/device/irqchip/mod.rs](file://src/device/irqchip/mod.rs#L5-L10)

### GICv3特性启用机制

类似地，`gicv3`特性的启用通过`#[cfg(all(feature = "gicv3", target_arch = "aarch64"))]`控制。`gicv3`模块的初始化流程包括GIC Distributor（GICD）、GIC Redistributor（GICR）和GIC Interrupt Translation Service（GITS）的配置。`primary_init_early`函数会根据`root_zone_config`中的`gic_config`字段判断是否为GICv3，并进行相应的初始化。

```mermaid
flowchart TD
Start([GICv3初始化]) --> PrimaryEarly["primary_init_early"]
PrimaryEarly --> MatchConfig["匹配GIC配置"]
MatchConfig --> |GICv3| GICInit["GIC.call_once: 初始化GIC结构"]
GICInit --> InfoLogs["输出GIC基地址信息"]
PrimaryEarly --> InitLPI["init_lpi_prop: 初始化LPI"]
PrimaryEarly --> GITSInit["gits_init (if GITS base != 0)"]
PrimaryEarly --> PENDING_VIRQS["PENDING_VIRQS.call_once"]
PrimaryEarly --> End([初始化完成])
```

**图示来源**  
- [src/device/irqchip/gicv3/mod.rs](file://src/device/irqchip/gicv3/mod.rs#L300-L350)
- [src/device/irqchip/mod.rs](file://src/device/irqchip/mod.rs#L12-L17)

## PCI与IOMMU特性

### PCI特性实现

`pci`特性通过`#[cfg(all(target_arch = "loongarch64", feature = "pci"))]`在`src/pci/mod.rs`中影响`cfg_base`函数的行为。当目标架构为`loongarch64`且启用了`pci`特性时，对于非零总线号的设备，其ECAM地址会额外加上`0x1000_0000`偏移。这体现了特性如何直接影响数据结构的计算逻辑。

```mermaid
flowchart TD
A["cfg_base(bdf)"] --> B{"目标架构为loongarch64<br/>且启用了pci特性?"}
B --> |是| C["bdf >> 8 != 0?"]
C --> |是| D["get_ecam_base() + (bdf << shift) + 0x1000_0000"]
C --> |否| E["get_ecam_base() + (bdf << shift)"]
B --> |否| E
```

**图示来源**  
- [src/pci/mod.rs](file://src/pci/mod.rs#L56-L62)

### IOMMU特性集成

`iommu`特性在`src/main.rs`中通过`use crate::arch::iommu::iommu_init;`和`iommu_init();`调用集成。该特性无条件启用IOMMU初始化，表明其设计为独立功能模块，不依赖于其他特定特性。

**本节来源**  
- [src/main.rs](file://src/main.rs#L45)
- [Cargo.toml](file://Cargo.toml#L22)

## 特性依赖与互斥关系

### 互斥逻辑：GICv2与GICv3

`gicv2`和`gicv3`特性在`src/device/irqchip/gicv2/mod.rs`和`src/device/irqchip/gicv3/mod.rs`中通过`panic!`语句实现互斥。例如，在`gicv2`的`primary_init_early`函数中，如果`ROOT_ARCH_ZONE_CONFIG.gic_config`为`GicConfig::Gicv3`，则会触发`panic!("GICv3 is not supported in this version of hvisor")`。反之，在`gicv3`模块中，若检测到`GicConfig::Gicv2`，也会触发类似的panic。这确保了在同一构建中不会同时启用两个不兼容的中断控制器。

**本节来源**  
- [src/device/irqchip/gicv2/mod.rs](file://src/device/irqchip/gicv2/mod.rs#L55-L57)
- [src/device/irqchip/gicv3/mod.rs](file://src/device/irqchip/gicv3/mod.rs#L305-L307)

## 特性对API与数据结构的影响

特性系统通过条件编译直接影响API的可见性和数据结构的定义。例如，在`src/device/irqchip/mod.rs`中，`gic_handle_irq`函数根据`feature = "gicv2"`或`feature = "gicv3"`调用不同的底层处理函数。同样，`Zone`结构的`mmio_init`方法会根据启用的特性调用`vgicv2_mmio_init`或`vgicv3_mmio_init`。这使得上层逻辑无需关心具体实现，由编译器根据特性选择正确的代码路径。

**本节来源**  
- [src/device/irqchip/mod.rs](file://src/device/irqchip/mod.rs#L20-L38)

## 构建命令与二进制影响

要启用特定特性，可使用`cargo build`命令并指定`--features`参数。例如，为`aarch64`平台构建并启用`gicv3`和`pci`特性，命令为：
```bash
cargo build --target aarch64-unknown-none --features "gicv3 pci"
```
启用更多特性会增加二进制文件的体积，因为编译器会链接所有启用模块的代码。然而，这通常会带来更好的运行时性能，因为避免了运行时的动态功能检测和分支。反之，精简的特性集可以生成更小的镜像，适用于资源受限的嵌入式环境。

**本节来源**  
- [Cargo.toml](file://Cargo.toml#L20-L90)
- 项目构建实践