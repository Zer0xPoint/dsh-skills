# dsh-skills

[DeepSeek Harness（DSH）](https://www.deepseek.com/harness/) 自用技能包，以单个可安装 bundle 形式发布。

## 技能

| 技能 | 做什么 | 触发方式 |
|---|---|---|
| `grill-dsh` | DSH 原生拷问：用结构化的 `ask_user_question` 轮次对方案或决策做压力测试；事实查找全部由代理自己完成（本地查找、子代理、绕过通道）。 | "grill"、"拷问"、"压力测试"、`/grill-dsh` |
| `grill-with-docs` | grill-dsh 访谈 + 主动领域建模：访谈中落定的术语写入项目 `GLOSSARY.md`，难以逆转的决策落成 `docs/adr/` 下的 ADR——会话中的思考以仓库文档的形式留存。 | "grill with docs"、"边拷问边写文档"、`/grill-with-docs` |

## 安装

DSH 插件管理器（**插件** → **添加插件**），或命令行：

```sh
dsh plugin --profile web add github:Zer0xPoint/dsh-skills
```

bundle 通过 `@deepseek-ai/dsh-skill-filesystem` 挂载技能，该包以 peer dependency 声明。

> 注意：用户级与项目级技能根目录的优先级高于 bundle 内置根目录。如果 `~/.dsh/skills/` 或项目的 `.dsh/skills/` 里留有这些技能的旧副本，请先删除，否则旧副本会盖住 bundle 版本。

## 目录结构

```
skills/
├── grill-dsh/          # DSH 原生拷问（ask_user_question 轮次、代理侧事实查找）
│   ├── SKILL.md
│   └── references/blocked-source-bypass.md
└── grill-with-docs/    # 拷问 + 术语表/ADR 沉淀
    ├── SKILL.md
    └── references/
        ├── ADR-FORMAT.md
        └── GLOSSARY-FORMAT.md
```

## 致谢

`grill-dsh` 与 `grill-with-docs` 是朝着 Matt Pocock 的 `grilling`、`grill-with-docs`、`domain-modeling` 技能（[mattpocock/skills](https://github.com/mattpocock/skills)，MIT 许可）方向的 DSH 原生化改编。`skills/grill-with-docs/references/` 下的 ADR 与术语表格式改编自其 `domain-modeling` 技能。

## 许可

MIT——见 [LICENSE](LICENSE)。
