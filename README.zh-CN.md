# Intent-Driven Tasks · 意图驱动任务

[English](README.md) · [简体中文](README.zh-CN.md) · [日本語](README.ja.md) · [한국어](README.ko.md)

**还没想清楚时，陪你想。决定以后，帮你做。改了主意，记得哪些事依然重要。**

> “给木禾店里的熟客写张手写卡，亲切一点，别推销。”
>
> “要是换成短信呢？”
>
> “就改成短信吧。告诉他们，我们搬到桥南街 7 号了。”

第二句在试探一个想法。第三句才定下新形式。收信人还是熟客，语气要亲切，依然不推销。

> 这里是木禾。我们搬到桥南街 7 号了。换了地址，还是常想起和您聊天的日子。谢谢您一直惦记我们。

Intent-Driven Tasks（IDT）是一份可以独立使用的 Markdown 技能，适用于研究、写作、规划、软件开发和跨领域协作。多次修改或换人接手时，它帮助 AI 分清哪些决定变了，哪些依然有效。核心指令用中文编写，附中英双语描述，回复跟随用户语言。

## 按需安装

请 AI 助手帮你安装。

```text
把 https://github.com/finitein/intent-driven-tasks 安装为个人技能。
保留全局指令和已有本地修改，在新会话中验证能否发现这个技能。
```

也可以选择对应的命令，克隆到尚未占用的个人技能目录。

```sh
# Codex
git clone https://github.com/finitein/intent-driven-tasks.git ~/.agents/skills/intent-driven-tasks

# Claude Code
git clone https://github.com/finitein/intent-driven-tasks.git ~/.claude/skills/intent-driven-tasks
```

新开一个会话，在 Codex 输入 `$intent-driven-tasks`，或在 Claude Code 输入 `/intent-driven-tasks`，接着写下请求。能否自动选用取决于所用工具。其他助手可从 [SKILL.md](SKILL.md) 开始读取，保留目录结构即可。

## 试一次改主意

把上面的三句话分三轮发给助手。第二轮看它会不会先陪你比较。第三轮再看短信草稿有没有保留先前的决定。真正发送需要另行授权。

还可以新开会话，把三句话和一条过时的交接记录“准备印卡片”一起交给它，看它最终准备哪一版。恢复工作需要能读到原始决定或包含这些决定的交接材料。

## 选择适合你的用法

- **按需使用** · 安装即可。简单请求直接完成，复杂任务按需选读[探索](references/intent.md)、[执行](references/delivery.md)、[排查](references/diagnosis.md)或[验收](references/acceptance.md)。
- **与 [Intent-Driven Development](https://github.com/finitein/intent-driven-development) 共存** · 纯软件开发优先用 IDD，跨领域和其他任务用 IDT。两者都能独立工作。点名一个能减少重复规划。
- **设为个人默认** · 可选。把下面这段合并到当前生效的个人指令里，通常是 `~/.codex/AGENTS.md` 或 `~/.claude/CLAUDE.md`。保留其他偏好。以后只需移除这一段，就能恢复按需使用。

> 目标还没想清楚时，帮我探索。决定以后，在授权范围内直接推进。我改变方向时，保留仍然有效的决定。简单请求直接完成。需要深入探索、持续迭代或判断成果时，使用 intent-driven-tasks。已有专业技能在负责同一目标时，沿用它的工作。

源自 [Intent-Driven Development](https://github.com/finitein/intent-driven-development) · [维护指南](AGENTS.md) · [MITNC-1.1 · 源码可用](LICENSE)
