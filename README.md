# dsh-skills

Self-used skills for [DeepSeek Harness (DSH)](https://www.deepseek.com/harness/), shipped as one installable bundle.

## Skills

| Skill | What it does | Trigger |
|---|---|---|
| `grill-dsh` | DSH-native grilling: stress-test a plan or decision through structured `ask_user_question` rounds; the agent does all fact-finding itself (local lookups, sub-agents, bypass channels). | "grill", "拷问", "压力测试", `/grill-dsh` |
| `grill-with-docs` | The grill-dsh interview plus active domain modeling: resolved terms go into a project `GLOSSARY.md`, hard-to-reverse decisions become ADRs under `docs/adr/`, so the session's thinking survives as repo docs. | "grill with docs", "边拷问边写文档", `/grill-with-docs` |

## Install

From the DSH plugin manager (**Plugins** → **Add plugin**), or from the command line:

```sh
dsh plugin --profile web add github:Zer0xPoint/dsh-skills
```

The bundle mounts its skills through `@deepseek-ai/dsh-skill-filesystem`, declared as a peer dependency.

> Note: user- and project-level skill roots take precedence over the bundled root. If you keep older copies of these skills under `~/.dsh/skills/` or a project's `.dsh/skills/`, remove them so the bundled versions win.

## Layout

```
skills/
├── grill-dsh/          # DSH-native grilling (ask_user_question rounds, agent-side fact-finding)
│   ├── SKILL.md
│   └── references/blocked-source-bypass.md
└── grill-with-docs/    # grilling + glossary/ADR writing
    ├── SKILL.md
    └── references/
        ├── ADR-FORMAT.md
        └── GLOSSARY-FORMAT.md
```

## Credits

`grill-dsh` and `grill-with-docs` are DSH-native adaptations in the spirit of Matt Pocock's `grilling`, `grill-with-docs`, and `domain-modeling` skills ([mattpocock/skills](https://github.com/mattpocock/skills), MIT). The ADR and glossary formats under `skills/grill-with-docs/references/` are adapted from his `domain-modeling` skill.

## License

MIT — see [LICENSE](LICENSE).
