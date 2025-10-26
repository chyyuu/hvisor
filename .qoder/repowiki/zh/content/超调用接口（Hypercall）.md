# 超调用接口（Hypercall）

<cite>
**本文档引用的文件**   
- [hypercall/mod.rs](file://src/hypercall/mod.rs)
- [arch/aarch64/hypercall.rs](file://src/arch/aarch64/hypercall.rs)
- [arch/x86_64/hypercall.rs](file://src/arch/x86_64/hypercall.rs)
- [arch/loongarch64/hypercall.rs](file://src/arch/loongarch64/hypercall.rs)
- [arch/riscv64/hypercall.rs](file://src/arch/riscv64/hypercall.rs)
- [arch/aarch64/trap.rs](file://src/arch/aarch64/trap.rs)
- [arch/x86_64/trap.rs](file://src/arch/x86_64/trap.rs)
- [arch/loongarch64/trap.rs](file://src/arch/loongarch64/trap.rs)
- [arch/riscv64/trap.rs](file://src/arch/riscv64/trap.rs)
- [config.rs](file://src/config.rs)
- [zone.rs](file://src/zone.rs)
</cite>

## 目录
1. [引言](#引言)
2. [超调用机制](#超调用机制)
3. [超调用接口列表](#超调用接口列表)
4. [安全检查机制](#安全检查机制)
5. [架构特定实现](#架构特定实现)
6. [性能开销与优化策略](#性能开销与优化策略)

## 引言
超调用（Hypercall）是Hypervisor暴露给客户机操作系统的核心API，允许客户机在需要时请求Hypervisor执行特权操作。本API文档详细描述了hvisor中所有公开的超调用接口，包括其调用机制、参数约定、功能描述和使用上下文。文档还涵盖了超调用的安全模型、跨平台实现差异以及性能考量。

## 超调用机制
客户机操作系统通过执行特定的CPU指令来触发超调用。该指令会引发一个异常，将控制权从客户机转移到Hypervisor。

- **aarch64架构**：客户机执行 `HVC` 指令。
- **x86_64架构**：客户机执行 `VMCALL` 指令。
- **riscv64架构**：客户机执行 `ECALL` 指令（在VS模式下）。
- **loongarch64架构**：客户机执行 `HVC` 指令。

Hypervisor在捕获到该异常后，会调用 `hypercall::HyperCall` 结构体的 `hypercall()` 方法。该方法接收三个参数：`code`（超调用号）、`arg0` 和 `arg1`（两个通用参数）。`hypercall()` 函数负责将 `code` 解码为 `HyperCallCode` 枚举，并根据该代码分发到相应的处理函数。

**Section sources**
- [hypercall/mod.rs](file://src/hypercall/mod.rs#L50-L100)
- [arch/aarch64/trap.rs](file://src/arch/aarch64/trap.rs#L210-L230)
- [arch/x86_64/trap.rs](file://src/arch/x86_64/trap.rs#L240-L250)
- [arch/riscv64/trap.rs](file://src/arch/riscv64/trap.rs#L180-L190)
- [arch/loongarch64/trap.rs](file://src/arch/loongarch64/trap.rs#L450-L460)

## 超调用接口列表
以下是hvisor中所有公开的超调用接口的完整列表。所有接口均通过 `hypercall()` 函数进行分发。

| 接口名称 | 调用号 | 参数 (寄存器) | 返回值 | 功能描述 |
| :--- | :--- | :--- | :--- | :--- |
| `HvVirtioInit` | 0 | `arg0`: 共享内存区域的物理地址 | `0` 表示成功 | 由特权域（zone0）调用，初始化Hypervisor与客户机之间的Virtio共享内存区域。 |
| `HvVirtioInjectIrq` | 1 | 无 | `0` 表示成功 | 由特权域（zone0）调用，将Virtio设备的中断注入到目标客户机域。 |
| `HvZoneStart` | 2 | `arg0`: 指向 `HvZoneConfig` 结构体的指针<br>`arg1`: `HvZoneConfig` 结构体的大小 | `0` 表示成功 | 由特权域（zone0）调用，创建并启动一个新的客户机域。`arg0` 必须指向一个有效的 `HvZoneConfig` 结构体。 |
| `HvZoneShutdown` | 3 | `arg0`: 要关闭的域ID | `0` 表示成功 | 由特权域（zone0）调用，关闭指定ID的客户机域。不能用于关闭zone0自身。 |
| `HvZoneList` | 4 | `arg0`: 指向 `ZoneInfo` 结构体数组的指针<br>`arg1`: 数组长度 | 成功写入的 `ZoneInfo` 条目数量 | 获取当前系统中所有客户机域的信息列表。`arg0` 指向的内存由调用者提供，用于存储返回的域信息。 |
| `HvClearInjectIrq` | 20 | 无 | `0` 表示成功 | 由特权域（zone0）调用，清除所有非特权域的Virtio中断注入状态。 |
| `HvIvcInfo` | 5 | `arg0`: 指向 `IvcInfo` 结构体的IPA（客户机物理地址） | `0` 表示成功 | 获取域间通信（IVC）的相关信息。此接口在x86_64、riscv64和loongarch64上未实现。 |
| `HvVirtioGetIrq` | 86 | `arg0`: 指向 `u32` 变量的指针 | `0` 表示成功 | 获取一个预定义的Virtio中断号。此接口主要用于x86_64平台。 |
| `HvConfigCheck` | 6 | `arg0`: 指向 `u64` 变量的指针 | `0` 表示成功 | 将当前的配置版本号（`CONFIG_MAGIC_VERSION`）写入 `arg0` 指向的内存位置，用于客户机进行版本兼容性检查。 |

**Section sources**
- [hypercall/mod.rs](file://src/hypercall/mod.rs#L20-L50)
- [hypercall/mod.rs](file://src/hypercall/mod.rs#L100-L250)

### 接口详细说明

#### `HvZoneStart`
此接口用于创建和启动一个新的客户机域。调用上下文要求：
- **调用者**：必须是特权域（zone0）。
- **参数**：
  - `arg0` 必须是一个指向 `HvZoneConfig` 结构体的有效指针。该结构体定义了新域的配置，包括内存区域、CPU分配、设备配置等。
  - `arg1` 必须等于 `core::mem::size_of::<HvZoneConfig>()`，以确保客户机使用的配置结构体版本与Hypervisor兼容。
- **流程**：Hypervisor首先验证调用者权限和参数大小，然后解析 `HvZoneConfig` 并创建新的 `Zone` 实例，最后通过IPI（处理器间中断）唤醒目标CPU以启动域。

**Section sources**
- [hypercall/mod.rs](file://src/hypercall/mod.rs#L150-L180)
- [zone.rs](file://src/zone.rs#L200-L250)
- [config.rs](file://src/config.rs#L100-L150)

#### `HvZoneShutdown`
此接口用于优雅地关闭一个客户机域。调用上下文要求：
- **调用者**：必须是特权域（zone0）。
- **参数**：`arg0` 为要关闭的域ID。
- **流程**：Hypervisor验证权限后，向该域的所有CPU发送关机IPI，等待它们关闭，然后清理该域的资源（如内存映射、中断控制器状态）并将其从全局域列表中移除。

**Section sources**
- [hypercall/mod.rs](file://src/hypercall/mod.rs#L180-L220)

#### `HvZoneList`
此接口用于查询系统中所有活动域的状态。调用上下文要求：
- **调用者**：任何域均可调用。
- **参数**：
  - `arg0` 指向一个由调用者分配的 `ZoneInfo` 结构体数组。
  - `arg1` 指定该数组的容量。
- **流程**：Hypervisor将所有域的信息复制到 `arg0` 指向的内存中，最多复制 `arg1` 个条目，并返回实际写入的条目数。

**Section sources**
- [hypercall/mod.rs](file://src/hypercall/mod.rs#L220-L250)
- [zone.rs](file://src/zone.rs#L150-L170)

## 安全检查机制
hvisor通过严格的权限检查来确保系统的安全性。所有管理操作（如创建、关闭域）都只能由特权域（zone0）执行。

- **权限验证**：每个超调用处理函数在执行关键操作前，都会调用 `is_this_root_zone()` 函数来检查当前调用者是否为zone0。
- **错误处理**：如果非特权域尝试执行管理操作，Hypervisor会返回 `EPERM` 错误码，并记录警告日志。
- **参数验证**：对于涉及内存指针的调用（如 `HvZoneStart`），Hypervisor会验证参数的大小和有效性，防止因版本不匹配或无效指针导致的错误。

**Section sources**
- [hypercall/mod.rs](file://src/hypercall/mod.rs#L155-L158)
- [hypercall/mod.rs](file://src/hypercall/mod.rs#L185-L188)
- [zone.rs](file://src/zone.rs#L175-L180)

## 架构特定实现
不同CPU架构在超调用号和参数的传递方式上有所不同，但最终都会被统一到 `hypercall()` 函数中处理。

- **aarch64**：在 `arch_handle_trap_el1` 函数中处理 `HVC64` 异常。超调用号和参数分别来自通用寄存器 `x0`、`x1` 和 `x2`。
- **x86_64**：在 `handle_vmexit` 函数中处理 `VMCALL` 退出。超调用号来自 `rax`，参数来自 `rdi` 和 `rsi`。
- **riscv64**：在 `sync_exception_handler` 函数中处理 `ECALL_VS` 异常。超调用号和参数来自 `a0`、`a1` 和 `a2` 寄存器。
- **loongarch64**：在 `handle_hvc` 函数中处理 `HVC` 异常。超调用号和参数来自 `a0`、`a1` 和 `a2` 寄存器。

此外，对于涉及内存地址转换的超调用（如 `HvZoneStart`），不同架构的实现也有所不同：
- **aarch64** 和 **riscv64**：直接使用传入的地址。
- **loongarch64**：需要将缓存内存地址转换为非缓存地址前缀。

**Section sources**
- [arch/aarch64/trap.rs](file://src/arch/aarch64/trap.rs#L210-L230)
- [arch/x86_64/trap.rs](file://src/arch/x86_64/trap.rs#L240-L250)
- [arch/riscv64/trap.rs](file://src/arch/riscv64/trap.rs#L180-L190)
- [arch/loongarch64/trap.rs](file://src/arch/loongarch64/trap.rs#L450-L460)
- [arch/aarch64/hypercall.rs](file://src/arch/aarch64/hypercall.rs#L50-L60)
- [arch/loongarch64/hypercall.rs](file://src/arch/loongarch64/hypercall.rs#L50-L60)

## 性能开销与优化策略
超调用是一种特权操作，其开销远高于普通函数调用，因为它涉及用户态到内核态再到Hypervisor的上下文切换。

- **开销来源**：主要开销在于CPU模式的切换和寄存器的保存/恢复。频繁的超调用会显著影响系统性能。
- **优化策略**：
  1. **批处理**：对于可以合并的操作，应设计批量接口，减少超调用次数。
  2. **共享内存**：对于数据交换，应优先使用共享内存区域（如Virtio的共享环），而不是通过超调用传递大量数据。
  3. **异步处理**：对于非阻塞操作，Hypervisor应尽快返回，避免在超调用中执行耗时任务。

**Section sources**
- [hypercall/mod.rs](file://src/hypercall/mod.rs)
- [arch/aarch64/trap.rs](file://src/arch/aarch64/trap.rs)
- [arch/x86_64/trap.rs](file://src/arch/x86_64/trap.rs)