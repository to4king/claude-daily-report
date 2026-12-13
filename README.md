# claude-daily-report

Claude / Anthropic の最新情報を毎日自動収集し、日本語のレポートとして Slack の自分宛て DM に投稿する日次ワークフローです。
Claude Code のスケジュール済みタスク（Routines）として動作し、タスク名は `claude-daily-reports` です。

## 概要

- **実行タイミング**: 平日（UTC 月〜金 23:00）。JST では火〜土曜の朝 8:00 頃に実行されます
- **基準日**: 日本時間（JST）。「前日」は実行日の前日 00:00〜23:59 JST
- **言語**: レポート本文・Slack 通知ともにすべて日本語
- **使用コネクタ**: Slack（通知）、Google Drive
- **成果物**: Slack の自分宛て DM へのレポート投稿

## ワークフロー

### 1. 前日の Anthropic 公式発表を調査

| 優先度 | ソース | 備考 |
|---|---|---|
| メイン | WebSearch（`site:anthropic.com/news`） | 直接アクセスは 403 になるため検索経由で取得 |
| 補完 | [Claude Code Releases](https://github.com/anthropics/claude-code/releases) | WebSearch 経由（`site:github.com/anthropics/claude-code/releases`） |
| 補完 | [Python SDK Releases](https://github.com/anthropics/anthropic-sdk-python/releases) | WebSearch 経由（`site:github.com/anthropics/anthropic-sdk-python/releases`） |
| 補完 | [TypeScript SDK Releases](https://github.com/anthropics/anthropic-sdk-typescript/releases) | WebSearch 経由（`site:github.com/anthropics/anthropic-sdk-typescript/releases`） |

ルール:

- 公式以外の二次情報（個人ブログ、SNS、まとめサイト）は採用しない
- 発表日が前日であることを必ず確認し、古い記事を新着として扱わない
- 不確実な情報は「未確認」と明記し、憶測で新機能として書かない
- GitHub Releases は実行環境から直接アクセスできないため WebSearch 経由で確認する。前日付けのリリースを確認できない場合は「未確認」と記載し、「リリースなし」とは断定しない

### 2. スラッシュコマンド / 標準スキルの紹介

- 3 つ紹介する
- 各項目に「名称 / 何ができるか / 具体的な使用例（コマンド例を含む）/ 出典リンク」を記載
- 日々の重複を減らすため、過去 3 日で紹介済みのものは扱わない

### 3. SNS ホットエントリの紹介

- X 上でバズっている AI 関連エントリを 3 つ紹介する
- 一昨日までに投稿され、ホットエントリ化しているものが対象
- 各項目に「概要 / 出典リンク」を記載
- 過去に紹介したものは対象外

### 4. レポート作成

**新発表があった場合**

各発表について次を記載します。

- タイトル
- 概要（3〜5 行）
- 公式リンク
- 実務での使いどころ（1〜2 行）

**新発表がなかった場合**

- 「新発表なし」と報告する
- 架空のニュースやエントリ紹介は行わない

### 5. Slack に通知

- 投稿先: 自分自身への DM
- 1 行目: `📋 Claude日次レポート(YYYY-MM-DD)`、続けて作成したレポート本文
- 区切り線（`---`）は使わない（Slack で表示エラーになるため）

## エラー時の方針

- 公式ソースにアクセスできない場合は、その旨を明記して Slack に通知し、取得できた範囲でレポートを作成する
- 不確実な情報は「未確認」と明記し、憶測で新機能として書かない

## 運用メモ

- 指示（プロンプト）の正本はスケジュール済みタスク `claude-daily-reports` の設定にあります。変更した場合は、この README も合わせて更新してください
- このリポジトリには現在 README のみが含まれます。ワークフローのロジックはすべてタスクのプロンプトに記述されています
