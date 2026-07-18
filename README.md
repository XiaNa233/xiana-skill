# xiana-skill

个人 Agent Skills 合集，用于 Cursor / Claude 等支持 Skill 的 AI 编码助手。

## 技术栈

- **形态**: Agent Skill（Markdown 指令包）
- **入口约定**: 每个 skill 目录下的 `SKILL.md`
- **可选附件**: `examples.md` 等同级参考文档

## 核心 Skills

| Skill | 目录 | 用途 |
|---|---|---|
| Architecture-Design | `skills/Architecture-Design/` | 输出可评审的技术/架构设计方案（Why → How → Flow → Impact） |
| web-animation | `skills/web-animation/` | 给静态 HTML 加动漫风视觉（背景、头像、动画、Mermaid） |
| write-readme | `skills/write-readme/` | 按通用骨架编写/重写项目 README |

## 环境要求

- 支持 Agent Skills 的客户端（如 Cursor）
- Git（用于克隆本仓库）

## 安装

```bash
git clone git@github.com:XiaNa233/xiana-skill.git
```

将需要的 skill 链到本机 skills 目录（按你实际使用的路径二选一或都做）：

```bash
# Cursor
ln -sfn "$(pwd)/skills/write-readme" ~/.cursor/skills/write-readme
ln -sfn "$(pwd)/skills/web-animation" ~/.cursor/skills/web-animation
ln -sfn "$(pwd)/skills/Architecture-Design" ~/.cursor/skills/Architecture-Design

# Claude Code / 兼容路径
ln -sfn "$(pwd)/skills/write-readme" ~/.claude/skills/write-readme
ln -sfn "$(pwd)/skills/web-animation" ~/.claude/skills/web-animation
ln -sfn "$(pwd)/skills/Architecture-Design" ~/.claude/skills/Architecture-Design
```

也可只链单个 skill，按需选用。

## 使用

在对话里直接提需求即可，例如：

- 「写个架构方案」→ Architecture-Design
- 「给这个 HTML 加点二次元风格」→ web-animation
- 「按通用结构写个 README」→ write-readme

也可显式点名 skill 名称。

## 项目结构

```
.
├── README.md
└── skills/
    ├── Architecture-Design/
    │   └── SKILL.md              # 架构设计方案
    ├── web-animation/
    │   └── SKILL.md              # 静态页动漫风
    └── write-readme/
        ├── SKILL.md              # README 编写
        └── examples.md           # 多形态 README 范例
```

## 技术说明

- **Skill 单元**: 一个目录 + `SKILL.md`；带 YAML frontmatter（`name` / `description`）便于自动发现
- **发现机制**: `description` 写清能力与触发场景；正文写流程与约束
- **渐进披露**: 细则、范例放同级附件（如 `examples.md`），主文件保持精简
- **无构建产物**: 纯文档仓库，改完即可被客户端读取（软链场景下即时生效）

## 开发工具推荐

- 任意 Markdown 编辑器
- Cursor（便于本地验证 skill 是否被正确触发）
