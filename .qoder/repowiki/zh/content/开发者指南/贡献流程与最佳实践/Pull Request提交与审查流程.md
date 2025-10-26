# Pull Request提交与审查流程

<cite>
**本文档引用的文件**  
- [CHANGELOG.md](file://CHANGELOG.md)
- [license_checker.sh](file://tools/license_checker.sh)
- [ci.yml](file://.github/workflows/ci.yml)
- [Cargo.toml](file://Cargo.toml)
- [Makefile](file://Makefile)
- [README.md](file://README.md)
- [README-zh.md](file://README-zh.md)
</cite>

## 目录
1. [简介](#简介)
2. [Pull Request工作流](#pull-request工作流)
3. [变更日志更新规范](#变更日志更新规范)
4. [PR描述技术要求](#pr描述技术要求)
5. [CI/CD流水线检查标准](#cicd流水线检查标准)
6. [代码审查重点](#代码审查重点)
7. [PR模板建议](#pr模板建议)
8. [结论](#结论)

## 简介
本文档定义了hvisor项目中Pull Request（PR）的完整工作流程，涵盖从分支创建、功能开发到代码提交的全过程。文档详细说明了如何根据变更内容更新`CHANGELOG.md`文件，以及在PR描述中提供充分的技术细节和测试证据。同时，解释了CI/CD流水线中各项检查的通过标准，并明确了代码审查的重点关注项，包括性能影响、安全性评估和架构一致性等方面。最后，提供了PR模板建议，确保每次提交都包含变更动机、影响范围和回滚方案。

## Pull Request工作流

hvisor项目的Pull Request工作流遵循标准的Git分支管理流程。开发者首先从主分支创建功能分支进行开发，完成编码后提交代码并推送至远程仓库，然后创建Pull Request请求合并。整个流程强调代码质量和可维护性，通过自动化工具和人工审查相结合的方式确保代码变更的正确性和稳定性。

**Section sources**
- [README.md](file://README.md)
- [README-zh.md](file://README-zh.md)

## 变更日志更新规范

所有对hvisor项目产生影响的代码变更都必须更新`CHANGELOG.md`文件。变更日志应按照以下格式进行更新：

- 在"## CURRENT - v0.2"章节下添加新的变更条目
- 使用"[platform] **架构名**: 变更描述 ([贡献者姓名](GitHub个人资料链接))"的格式
- 变更描述应简洁明了，准确反映变更内容
- 确保贡献者姓名和GitHub链接正确无误

例如，添加新平台支持时应写为："[platform] **riscv64**: Add support for Megrez / Milk-V platforms ([Jingyu Liu](https://github.com/liulog))"。

**Section sources**
- [CHANGELOG.md](file://CHANGELOG.md)

## PR描述技术要求

Pull Request描述必须包含以下技术信息：

- **变更动机**：详细说明为什么需要进行此项变更，解决的问题或实现的功能
- **技术实现**：描述采用的技术方案和实现细节，包括关键算法或数据结构
- **测试证据**：提供完整的测试结果，包括单元测试、集成测试和系统测试的输出
- **影响范围**：分析变更对现有功能的影响，包括兼容性考虑
- **回滚方案**：提供如果变更出现问题时的回滚步骤和预期结果

PR描述应使用清晰的技术语言，避免模糊表述，确保审查者能够充分理解变更的意图和实现方式。

**Section sources**
- [README.md](file://README.md)
- [README-zh.md](file://README-zh.md)

## CI/CD流水线检查标准

hvisor项目的CI/CD流水线包含多项自动化检查，所有检查必须通过才能合并PR。主要检查项及其通过标准如下：

### 许可证验证（license_checker.sh）
该脚本检查所有Rust源文件是否包含正确的版权信息。通过标准为：
- 所有`.rs`文件的第一行必须是"// Copyright (c) 2025 Syswonder"
- 脚本执行返回码为0表示通过

### Rust格式化检查
使用`cargo fmt`进行代码格式化检查。通过标准为：
- 执行`make fmt-test`命令不产生任何格式化差异
- 代码风格符合Rust社区标准

### 跨平台构建测试
在多种架构上进行构建测试，包括aarch64、riscv64和loongarch64等。通过标准为：
- 在所有目标平台上成功完成编译
- 不产生编译警告或错误

### 单元测试和系统测试
执行全面的测试套件。通过标准为：
- 所有单元测试通过（`make test`）
- 系统测试通过（`make stest`）
- 测试覆盖率符合项目要求

```mermaid
graph TD
A[代码提交] --> B[许可证检查]
B --> C{通过?}
C --> |是| D[Rust格式化检查]
C --> |否| Z[检查失败]
D --> E{通过?}
E --> |是| F[跨平台构建测试]
E --> |否| Z
F --> G{通过?}
G --> |是| H[单元测试]
G --> |否| Z
H --> I{通过?}
I --> |是| J[系统测试]
I --> |否| Z
J --> K{通过?}
K --> |是| L[检查通过]
K --> |否| Z
```

**Diagram sources**
- [tools/license_checker.sh](file://tools/license_checker.sh)
- [.github/workflows/ci.yml](file://.github/workflows/ci.yml)

**Section sources**
- [tools/license_checker.sh](file://tools/license_checker.sh)
- [.github/workflows/ci.yml](file://.github/workflows/ci.yml)
- [Makefile](file://Makefile)

## 代码审查重点

代码审查应重点关注以下方面：

### 性能影响
- 评估变更对系统性能的影响
- 检查是否存在性能瓶颈或资源浪费
- 确认时间复杂度和空间复杂度合理

### 安全性评估
- 检查是否存在安全漏洞，如缓冲区溢出、空指针解引用等
- 确认内存管理正确，无内存泄漏
- 验证输入验证和错误处理机制

### 架构一致性
- 确保代码风格与项目整体一致
- 检查模块划分是否合理，职责是否清晰
- 确认遵循分离内核设计原则

### 代码质量
- 函数和模块的单一职责原则
- 适当的注释和文档
- 错误处理的完整性

**Section sources**
- [src](file://src)
- [Cargo.toml](file://Cargo.toml)

## PR模板建议

建议使用以下PR模板，确保每次提交都包含必要的信息：

```
## 变更动机
[详细说明变更的原因和背景]

## 技术实现
[描述技术方案和关键实现细节]

## 测试证据
[提供测试结果和验证方法]

## 影响范围
[分析对现有功能的影响]

## 回滚方案
[提供出现问题时的回滚步骤]
```

此模板有助于审查者快速理解PR内容，提高审查效率和质量。

**Section sources**
- [README.md](file://README.md)
- [README-zh.md](file://README-zh.md)

## 结论
本文档定义了hvisor项目完整的Pull Request提交与审查流程。通过规范化的流程和严格的检查标准，确保代码质量和项目稳定性。开发者应严格遵守本文档规定，提交高质量的代码变更，共同维护hvisor项目的健康发展。