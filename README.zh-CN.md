<div align="center">
  <a name="readme-top"></a>

  # 我的 Agent Skills
  **English** · [简体中文](README.zh-CN.md)

  <p>
    精选的 <a href="https://agentskills.io/home">Agent Skills</a>
  </p>
</div>


## 安装

安装指定 skill：

```bash
pnpx skills add meet-student/skills --skill='mobile-web-adaptation'
```

安装全部 skills：

```bash
pnpx skills add meet-student/skills --skill='*'
```

或全局安装：

```bash
pnpx skills add meet-student/skills --skill='*' -g
```

更多 CLI 用法请参考 [skills](https://github.com/vercel-labs/skills)。

## Skills

### 手动维护

> 根据实际项目经验与最佳实践手动编写。

| Skill | 描述 |
|-------|------|
| [mobile-web-adaptation](skills/mobile-web-adaptation) | 使用 HTML/CSS/JS 最佳实践构建或改造移动端友好的网页，覆盖响应式布局、触控交互、滚动行为、键盘与输入处理以及浏览器兼容细节 |

## 项目结构

```
.
├── skills/                     # Skills 输出目录
│   └── {skill-name}/
│       ├── SKILL.md            # Skill 入口与索引
│       └── references/
│           └── *.md            # 按主题分类的参考文件
├── AGENTS.md                   # AI Agent 编写规范
├── LICENSE.md
├── README.md
└── package.json
```

## 添加新 Skill

1. 在 `skills/` 下新建目录，目录名即 skill 名（kebab-case）
2. 创建 `SKILL.md`，包含 frontmatter（`name`、`description`）和分类参考索引
3. 在 `references/` 目录下按主题创建参考文件
4. 更新本 README 中的 Skills 列表

参考 [AGENTS.md](AGENTS.md) 了解完整编写规范。

## License

[MIT](LICENSE.md)
