---
name: grill-with-docs
description: DSH-native grilling that also writes docs — a project glossary and ADRs — as decisions land during the interview. Use when the user wants to stress-test a plan or design AND keep a written decision record, says 'grill with docs'/'拷问并落文档'/'边拷问边写文档', or invokes /grill-with-docs.
---

# grill-with-docs：拷问 + 文档沉淀

一次不留情的访谈（grill-dsh 协议）加主动领域建模：决策在访谈中成形的当下就写下来——项目术语表与 ADR——让会话的产出活过会话本身。

## 组成

1. **访谈引擎**：遵循 `grill-dsh` 技能——设计树、用 `ask_user_question` 按前沿轮次推进（每轮 6–8 题、选项对象化、推荐项放最前并在 label 加「（推荐）」）、事实查找全在代理侧（本地查找、子代理）、用户确认达成共识之前不付诸执行。它可用时用 Skill 工具加载（两个技能同属一个 bundle，通常都在）；确实不可用时，按同样协议就地执行。
2. **文档纪律**：以下各节叠加在访谈之上，从第一轮到最后一步都生效。

## 文档放哪

- 文档归属于被拷问的项目：项目仓库根目录 `GLOSSARY.md`，决策进 `docs/adr/NNNN-slug.md`。懒创建——有第一个术语/第一份 ADR 才建文件。
- 会话工作区不是项目仓库时，问用户文档归属，或写入工作区按用途划分的子目录（如 `docs/grill/`）并明说；不要散落在工作区根目录。
- 运行时提供受管项目文档（Mnemon `mnemon_document_*` 工具）时，把落定的决策与术语表摘要同步一份过去；仓库文件仍是事实源——它们会进 git。

## 访谈进行中

### 对照术语表挑战

用户使用的术语与 `GLOSSARY.md` 既有语言冲突时立即指出："术语表里 'cancellation' 定义为 X，你刚才的用法像 Y。以哪个为准？"

### 磨利模糊语言

模糊或一词多义的术语，提出精确的正名："你说的 'account' 指 Customer 还是 User？这是两个东西。"

### 用具体场景讨论

讨论领域关系时，虚构边界场景去压测，迫使你把概念边界说精确。

### 与现实交叉核对

用户陈述某物如何运作时，自己去查代码/配置/文档核实（代理侧查找，绝不把能自查的事丢给用户），发现矛盾就摆出来："你的代码是整单取消，但你刚说可以部分取消。哪个对？"

### 术语表就地更新

术语一落定就更新 `GLOSSARY.md`，不要攒批。格式见 [references/GLOSSARY-FORMAT.md](references/GLOSSARY-FORMAT.md)。术语表里不许有实现细节——它是术语表，仅此而已。

### ADR 要节制：三条都成立才写

1. **难以逆转**：日后改主意的代价真实存在。
2. **脱离上下文会令人意外**：后来的读者会问"为什么这么做？"。
3. **真实权衡的结果**：存在过真正的备选方案，因具体理由选了其一。

缺一条就不写 ADR。格式与编号见 [references/ADR-FORMAT.md](references/ADR-FORMAT.md)。决策变更时：写新 ADR，把被放弃的方案列进 Considered Options，删掉旧 ADR——git 替你保存历史。

## 收敛

前沿为空 **且** 文档如实反映会话结论时才算完成：每个落定术语进了术语表，每个难以逆转的决策有了 ADR（或被有意识地跳过）。向用户汇报写了哪些文档，用户确认达成共识后才进入执行。
