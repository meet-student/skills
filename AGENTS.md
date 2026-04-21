# Skills 编写规范

本仓库用于维护个人精选的 [Agent Skills](https://agentskills.io/home) 合集。

编写 Skill 时请严格遵循最佳实践：
https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices

- 专注于 Agent 可操作的能力与实用模式
- 忽略面向用户的入门介绍、安装指引等通识内容
- 忽略 LLM 训练数据中已有的常识性内容
- 保持 Skill 尽量简洁，避免创建过多参考文件

## 仓库结构

```
.
├── skills/                     # Skills 输出目录
│   └── {skill-name}/
│       ├── SKILL.md            # Skill 入口与索引（必须）
│       └── references/
│           └── *.md            # 按主题分类的参考文件
├── AGENTS.md                   # 本文件
├── LICENSE.md
├── README.md
└── package.json
```

## 文件格式

### `SKILL.md`

Skill 的入口索引文件，名称使用 `kebab-case`。

```markdown
---
name: {name}
description: {一句话描述，说明 skill 的适用场景}
---

# {Skill 标题}

## 目标

简要说明 skill 的核心目标。

## 核心参考

| 主题 | 描述 | 参考文件 |
|------|------|----------|
| ... | ... | [file](references/file.md) |

## 功能模块

### 模块 A

| 主题 | 描述 | 参考文件 |
|------|------|----------|
| ... | ... | [file](references/file.md) |
```

### `references/*.md`

单一主题的参考文件，每个文件聚焦一个概念。

```markdown
---
name: {name}
description: {description}
---

# {概念名称}

简要描述此文件覆盖的内容。

## 用法

代码示例与实用模式。

## 关键要点

- 重要细节 1
- 重要细节 2
```

## 编写原则

1. **面向 Agent** — 不要照抄文档；为 LLM 消费而合成提炼
2. **实用优先** — 聚焦使用模式与代码示例
3. **保持简洁** — 去除冗余，保留核心信息
4. **一文一概念** — 大主题拆分为多个 references 文件
5. **附上代码** — 始终提供可运行的代码示例
6. **解释原因** — 不只说怎么用，还要说何时用、为什么用
