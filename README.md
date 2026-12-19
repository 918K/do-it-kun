# do-it-kun

`do-it-kun` 是一个端到端实现 skill：接收一张工单、一份 spec 或当前对话中已经明确的任务，然后完成从代码阅读、最小实现、测试验证到提交和审查的完整流程。

它的核心原则是：**先理解影响范围，再选择能够完整解决问题的最小改动**。不为了“以后可能有用”增加抽象、配置或无关功能。

## 特性

- **端到端执行**：从任务理解一直到可运行、已提交、已审查的改动。
- **先读后写**：修改前检查调用方、被调用方、测试、配置和导出，明确真实影响范围。
- **最小完整方案**：优先复用现有代码和平台能力，避免过度设计。
- **测试先行**：优先在已有测试边界上使用 TDD；没有相关工具时手动执行 red-green-refactor。
- **审查后修复**：对本次提交进行正确性、安全性、负载、测试、性能和简洁性审查，并修复必须处理的问题。
- **清晰的职责边界**：默认只提交到当前分支，不自动推送、不创建 PR、不合并代码。

## 执行流程

1. **获取任务**：读取工单、spec 或对话中已经确定的计划。
2. **阅读影响范围**：追踪数据流、存储位置、调用关系和预期负载。
3. **选择最小完整方案**：只做完成当前任务所必需的改动。
4. **测试先行实现**：优先复用现有测试边界，并修复受影响的调用方和测试。
5. **验证**：运行相关类型检查和测试，最后运行完整测试套件。
6. **提交**：使用描述实际改动的提交信息提交到当前分支。
7. **审查与修复**：审查本次提交，修复问题后再次提交。

如果任务本身仍不明确，skill 会停止实现，并建议先进行需求澄清，而不是自行扩大范围。

## 安装

将仓库克隆到 Pi 的 skills 目录。Windows PowerShell 示例：

```powershell
git clone https://github.com/918K/do-it-kun.git "$HOME\.pi\agent\skills\do-it-kun"
```

如果目标目录已经存在，可以进入目录后更新：

```powershell
cd "$HOME\.pi\agent\skills\do-it-kun"
git pull
```

## 使用

安装后，可以直接调用：

```text
/do-it-kun
```

也可以附带任务或工单，例如：

```text
do it：实现 docs/tickets/user-login/01-login-form.md
```

```text
implement this：按照 docs/specs/user-login.md 完成登录功能。
```

### 执行级别

默认使用 `full`，完整执行实现、验证、提交和审查流程。

- `do-it-kun lite`：完成所要求的最小实现，并给出一个更小方案供选择。
- `do-it-kun ultra`：在完整流程之外，对缺乏需求依据的部分进一步提出质疑。

## 可选协作 skill

以下 skill 能增强执行流程，但不是仓库文件运行的硬依赖：

- `tdd`：辅助测试先行开发。
- `code-review`：辅助审查本次会话产生的提交。

无法调用这些 skill 时，`do-it-kun` 会按照内置规则手动执行测试先行和代码审查。

## 仓库结构

```text
do-it-kun/
├── README.md   # 项目说明
└── SKILL.md    # 完整执行规则与约束
```

完整规则请参阅 [SKILL.md](SKILL.md)。

## 来源

本 skill 派生自 Matt Pocock（[@mattpocock](https://github.com/mattpocock)）的 [`implement`](https://github.com/mattpocock/skills/tree/main/skills/engineering/implement)，原始许可证为 MIT，并加入了额外的工作流约束。

当前版本：`1.2.0`
