# Intent-Driven Tasks

[English](README.md) · [简体中文](README.zh-CN.md) · [日本語](README.ja.md) · [한국어](README.ko.md)

**迷っているときは一緒に考え、決まったら動く。方針が変わっても、大切なことは引き継ぐ。**

> 「木の葉の常連さんに手書きのカードを送りたい。温かい言葉で、売り込みはなしで。」
>
> 「SMS にするのはどうかな？」
>
> 「SMS にしよう。南町7番地に移転したことも伝えて。」

2通目は相談、3通目で形式が決まりました。届ける相手も、売り込みを控える方針もそのままです。

> 木の葉です。南町7番地に移転しました。場所は変わっても、皆さんと交わしたお話をよく思い出します。いつもありがとうございます。

Intent-Driven Tasks（IDT）は、調査、執筆、企画、ソフトウェア開発などに単独で使える Markdown スキルです。修正や引き継ぎを重ねても、どの決定が今も有効かを見極める手助けをします。本体は中国語、検索用の説明は英語と中国語で、応答にはユーザーの言語を使います。

## 必要なときに使う

エージェントにインストールを頼めます。

```text
https://github.com/finitein/intent-driven-tasks を個人用スキルとしてインストールしてください。
全体設定とローカルの変更はそのままに、新しいセッションで認識されるか確認してください。
```

手動の場合は環境に合うコマンドを選び、未使用のディレクトリにクローンします。

```sh
# Codex
git clone https://github.com/finitein/intent-driven-tasks.git ~/.agents/skills/intent-driven-tasks

# Claude Code
git clone https://github.com/finitein/intent-driven-tasks.git ~/.claude/skills/intent-driven-tasks
```

新しいセッションで、Codex なら `$intent-driven-tasks`、Claude Code なら `/intent-driven-tasks` に続けて依頼を入力します。自動選択は環境によります。他のエージェントではフォルダー構成を保ち、[SKILL.md](SKILL.md) から読み始めます。

## 方針を変えてみる

冒頭の依頼を1通ずつ送ってみてください。2通目で相談に乗り、3通目で以前の決定を守った文案ができるかを確認します。実際の送信には別途許可が必要です。

引き継ぎを試すには、新しいセッションに3通の依頼と古いメモ「カードを印刷する」を渡します。どちらを用意するでしょうか。再開には、元の決定か、それを含む引き継ぎ資料が必要です。

## 使い方を選ぶ

- **必要なときだけ** · インストールだけで使えます。簡単な依頼はそのまま処理し、必要に応じて[探索](references/intent.md)、[実行](references/delivery.md)、[原因調査](references/diagnosis.md)、[検証](references/acceptance.md)を参照します。
- **[Intent-Driven Development](https://github.com/finitein/intent-driven-development) と併用** · 開発だけなら IDD、分野をまたぐ仕事やそれ以外には IDT を推奨します。どちらも単独で使えます。片方を指定すると計画の重複を減らせます。
- **個人の標準にする** · 任意で、現在有効な個人設定（通常は `~/.codex/AGENTS.md` または `~/.claude/CLAUDE.md`）に以下の段落を追加します。他の設定は残し、元に戻すときはこの段落だけを削除します。

> 目的が曖昧なうちは一緒に考え、決まったら許可した範囲で進めてください。方針が変わっても有効な決定は引き継ぎ、簡単な依頼には直接応えてください。探索、反復作業、成果の評価には intent-driven-tasks を使い、同じ目的を担当する専門スキルがあればその作業を引き継いでください。

[Intent-Driven Development](https://github.com/finitein/intent-driven-development) を基に作成 · [開発者向けガイド](AGENTS.md) · [MITNC-1.1 · ソース公開](LICENSE)
