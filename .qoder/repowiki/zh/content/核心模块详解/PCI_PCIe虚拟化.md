# PCI/PCIe虚拟化

<cite>
**本文档引用的文件**   
- [pci.rs](file://src/pci/pci.rs)
- [bridge.rs](file://src/pci/bridge.rs)
- [endpoint.rs](file://src/pci/endpoint.rs)
- [pcibar.rs](file://src/pci/pcibar.rs)
- [phantom_cfg.rs](file://src/pci/phantom_cfg.rs)
- [mod.rs](file://src/pci/mod.rs)
- [zone.rs](file://src/zone.rs)
- [config.rs](file://src/config.rs)
</cite>

## 目录
1. [引言](#引言)
2. [PCI总线枚举机制](#pci总线枚举机制)
3. [PCI桥接器与端点设备虚拟化](#pci桥接器与端点设备虚拟化)
4. [BAR资源映射与访问拦截](#bar资源映射与访问拦截)
5. [配置空间虚拟化](#配置空间虚拟化)
6. [设备直通配置方法](#设备直通配置方法)
7. [I/O端口与MMIO访问虚拟化路径](#io端口与mmio访问虚拟化路径)
8. [DMA地址转换与中断分配](#dma地址转换与中断分配)
9. [性能优化策略](#性能优化策略)

## 引言
hvisor的PCI/PCIe虚拟化功能实现了对物理PCI设备的发现、配置和虚拟化，支持将物理设备安全地分配给特定虚拟机（Zone）。该系统通过ECAM（Enhanced Configuration Access Mechanism）机制枚举PCI设备，利用虚拟化技术拦截和处理客户机对PCI配置空间、BAR资源的访问，并通过IOMMU实现DMA地址转换。本文档详细阐述了PCI总线枚举、设备虚拟化、资源映射及安全暴露等核心机制。

## PCI总线枚举机制
PCI总线枚举是PCI/PCIe虚拟化的基础，负责发现和识别系统中的所有物理PCI设备。hvisor通过ECAM机制访问PCI配置空间，解析设备类型并初始化相应的虚拟化配置。

```mermaid
flowchart TD
Start([开始PCI初始化]) --> CheckFeature{"PCI功能是否启用?"}
CheckFeature --> |否| SkipInit[跳过PCI初始化]
CheckFeature --> |是| CheckNum{"设备数量为0?"}
CheckNum --> |是| End1([结束])
CheckNum --> |否| SetECAM[设置ECAM基地址]
SetECAM --> RegisterMMIO[注册ECAM MMIO处理程序]
RegisterMMIO --> ProbeDevices[探测分配的PCI设备]
ProbeDevices --> ClassifyDevice{"设备类型"}
ClassifyDevice --> |端点设备| CreateEndpoint[创建EndpointConfig]
ClassifyDevice --> |桥接器| CreateBridge[创建BridgeConfig]
ClassifyDevice --> |主机桥| CreateHostBridge[创建主机桥配置]
CreateEndpoint --> NextDevice
CreateBridge --> NextDevice
CreateHostBridge --> NextDevice
NextDevice --> ProcessAll{"所有设备处理完毕?"}
ProcessAll --> |否| ProbeDevices
ProcessAll --> |是| InitBARs[初始化BAR区域]
InitBARs --> GenerateVDevs[生成虚拟设备]
GenerateVDevs --> End2([PCI初始化完成])
```

**图示来源**
- [pci.rs](file://src/pci/pci.rs#L150-L250)

**本节来源**
- [pci.rs](file://src/pci/pci.rs#L150-L250)
- [mod.rs](file://src/pci/mod.rs#L70-L108)

## PCI桥接器与端点设备虚拟化
PCI桥接器和端点设备的虚拟化通过`BridgeConfig`和`EndpointConfig`结构体实现，分别处理PCI桥和终端设备的配置空间与BAR资源。

### 桥接器虚拟化
`BridgeConfig`结构体管理PCI桥设备的BAR寄存器状态，通过`bars_init`方法初始化BAR值，并生成对应的虚拟设备配置。

```mermaid
classDiagram
class BridgeConfig {
+bars : [PciBar; 2]
+bdf : usize
+new(bdf : usize) BridgeConfig
+bars_init(bar_id : usize, origin_val : u32, val : u32) void
+get_regions() Vec~BarRegion~
+generate_vbridge() PhantomCfg
}
class PciBar {
+val : u32
+bar_type : BarType
+size : usize
+init(origin_val : u32, val : u32) void
+is_mutable() bool
+mem_type_64() bool
+get_32b_region() BarRegion
+get_64b_region(lower : BarRegion) BarRegion
+generate_vbar() VirtPciBar
}
class BarRegion {
+start : usize
+size : usize
+bar_type : BarType
}
BridgeConfig --> PciBar : "包含"
PciBar --> BarRegion : "生成"
```

**图示来源**
- [bridge.rs](file://src/pci/bridge.rs#L15-L70)
- [pcibar.rs](file://src/pci/pcibar.rs#L5-L50)

### 端点设备虚拟化
`EndpointConfig`结构体处理PCI端点设备的配置，包括扩展能力（如SR-IOV）的检测与处理，确保虚拟化环境的安全性。

```mermaid
sequenceDiagram
participant EP as EndpointConfig
participant PCI as PCI配置空间
participant Phantom as PhantomCfg
EP->>PCI : 读取CAP_PTR_OFF
PCI-->>EP : 返回能力指针
EP->>EP : 检查是否为PCIe设备
EP->>EP : 遍历扩展能力链
EP->>PCI : 读取扩展能力头
PCI-->>EP : 返回能力ID
EP->>EP : 检测SR-IOV能力
EP->>EP : 记录SR-IOV前后节点偏移
EP->>EP : 生成虚拟设备配置
EP->>Phantom : 调用generate_vep()
Phantom-->>EP : 返回PhantomCfg实例
```

**图示来源**
- [endpoint.rs](file://src/pci/endpoint.rs#L40-L150)
- [phantom_cfg.rs](file://src/pci/phantom_cfg.rs#L50-L100)

**本节来源**
- [bridge.rs](file://src/pci/bridge.rs#L15-L70)
- [endpoint.rs](file://src/pci/endpoint.rs#L40-L150)

## BAR资源映射与访问拦截
BAR（Base Address Register）资源的虚拟化是PCI设备功能实现的关键，hvisor通过`pcibar.rs`模块实现BAR的探测、映射和访问拦截。

### BAR类型与大小探测
系统通过向BAR写入0xFFFFFFFF并读回值来确定资源大小和类型。

```mermaid
flowchart LR
WriteAllF[向BAR写入0xFFFFFFFF] --> ReadBack[读回值]
ReadBack --> FindFixBit[查找最低位0]
FindFixBit --> CalcSize[计算大小 = 1 << (bit + 1)]
CalcSize --> DetermineType[根据bit0和bit1-2确定类型]
DetermineType --> IO[IO空间]
DetermineType --> Mem32[32位内存空间]
DetermineType --> Mem64[64位内存空间]
```

**本节来源**
- [pcibar.rs](file://src/pci/pcibar.rs#L50-L100)

## 配置空间虚拟化
`phantom_cfg.rs`模块实现了PCI配置空间的安全虚拟化，通过`PhantomCfg`结构体拦截客户机对未分配设备的访问，防止信息泄露。

### 虚拟设备处理流程
当客户机访问未分配的PCI设备时，系统返回预设的虚拟设备头，屏蔽真实设备信息。

```mermaid
sequenceDiagram
participant Guest as 客户机
participant Handler as mmio_pci_handler
participant Phantom as PhantomCfg
Guest->>Handler : 访问PCI配置空间
Handler->>Handler : 提取BDF和寄存器地址
Handler->>Handler : 检查设备是否已分配
alt 设备已分配
Handler->>Handler : 直接访问物理设备
Handler-->>Guest : 返回真实值
else 设备未分配
Handler->>Phantom : 查找或创建PhantomCfg
Phantom->>Phantom : 处理寄存器访问
alt 访问设备头
Phantom-->>Handler : 返回PHANTOM_DEV_HEADER
else 访问BAR寄存器
Phantom->>Phantom : 读写虚拟BAR值
Phantom-->>Handler : 返回虚拟值
else 其他寄存器
Phantom->>Handler : 执行默认访问
end
Handler-->>Guest : 返回虚拟化值
end
```

**图示来源**
- [phantom_cfg.rs](file://src/pci/phantom_cfg.rs#L100-L300)
- [pci.rs](file://src/pci/pci.rs#L300-L350)

**本节来源**
- [phantom_cfg.rs](file://src/pci/phantom_cfg.rs#L100-L300)

## 设备直通配置方法
设备直通通过配置文件将物理PCI设备分配给特定虚拟机（Zone），实现高性能的设备访问。

### 配置步骤
1. 在`HvZoneConfig`中指定`num_pci_devs`和`alloc_pci_devs`数组
2. 系统在`pci_init`阶段注册ECAM MMIO处理程序
3. 为每个分配的设备创建`EndpointConfig`或`BridgeConfig`
4. 初始化BAR区域并生成虚拟设备镜像

**本节来源**
- [config.rs](file://src/config.rs#L100-L150)
- [pci.rs](file://src/pci/pci.rs#L150-L250)

## I/O端口与MMIO访问虚拟化路径
I/O端口和MMIO访问通过统一的MMIO处理框架进行虚拟化，确保对PCI资源的安全访问。

```mermaid
flowchart TB
GuestAccess[客户机访问I/O或MMIO] --> FindHandler[查找MMIO处理程序]
FindHandler --> IsECAM{"是否ECAM地址?"}
IsECAM --> |是| HandlePCI[mmio_pci_handler处理]
IsECAM --> |否| IsBAR{"是否BAR地址?"}
IsBAR --> |是| HandleBAR[mmio_pci_bar_handler处理]
IsBAR --> |否| DefaultHandler[默认处理程序]
HandlePCI --> Complete[完成访问]
HandleBAR --> Complete
DefaultHandler --> Complete
```

**本节来源**
- [pci.rs](file://src/pci/pci.rs#L300-L350)
- [zone.rs](file://src/zone.rs#L50-L80)

## DMA地址转换与中断分配
DMA地址转换依赖于IOMMU硬件支持，确保设备DMA操作的安全性。

### DMA地址转换流程
```mermaid
sequenceDiagram
participant Device as PCI设备
participant IOMMU as IOMMU
participant Host as 主机物理地址
Device->>IOMMU : 发起DMA请求
IOMMU->>IOMMU : 查找页表
IOMMU->>Host : 转换为真实物理地址
Host-->>Device : 完成DMA操作
```

**本节来源**
- [pci.rs](file://src/pci/pci.rs#L180-L200)
- [arch/aarch64/iommu.rs](file://src/arch/aarch64/iommu.rs)

## 性能优化策略
hvisor通过以下策略优化PCI虚拟化性能：
- 批量处理BAR初始化，减少配置空间访问次数
- 使用静态虚拟设备头（PHANTOM_DEV_HEADER）避免动态生成
- 优化MMIO处理路径，减少函数调用开销
- 利用IOMMU硬件加速DMA地址转换

**本节来源**
- [pci.rs](file://src/pci/pci.rs)
- [pcibar.rs](file://src/pci/pcibar.rs)
- [phantom_cfg.rs](file://src/pci/phantom_cfg.rs)