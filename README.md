# Weekly News

研究論文や機関の報告から、図解付きの日本語ブリーフィングを作るAgent Skillです。

## Codexで使う

リポジトリを取得し、`SKILL.md` と付属ファイルをまとめたフォルダを、利用するプロジェクトの `.agents/skills/` に置きます。

```sh
mkdir -p .agents/skills
git clone https://github.com/amatsubara0624/weekly-news-briefing.git .agents/skills/weekly-news-briefing
```

インストール後は `$weekly-news-briefing` で呼び出せます。

> $weekly-news-briefing を使って、この3本の資料から、図解と出典を付けた日本語の研究ブリーフィングを作ってください。

新しい記事や論文を収集する場合は、原文へアクセスできる環境が必要です。

[スキルの定義](SKILL.md) · [Codexのスキルガイド](https://learn.chatgpt.com/docs/build-skills)
