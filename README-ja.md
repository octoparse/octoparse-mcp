# Octoparse MCP Server

[![Octoparse](https://img.shields.io/badge/Octoparse-公式サイト-0055FF?style=flat-square)](https://www.octoparse.com/)
[![Docs](https://img.shields.io/badge/Docs-MCPガイド-00A870?style=flat-square)](https://docs.octoparse.com/ja/mcp)
[![MCP](https://img.shields.io/badge/MCP-17ツール-6E40C9?style=flat-square)](https://docs.octoparse.com/ja/mcp)

[English](README.md) | [日本語](README-ja.md)

Octoparse MCP Server は、MCP 対応の AI エージェントやクライアントを Streamable HTTP 経由で Octoparse Cloud に接続します。680 以上の公式テンプレート（Template Gallery）の検索・実行、Cloud Agent（Quick Run / Build & Run）による自然言語でのカスタム収集・再利用スクレイパー作成、既存タスクの管理・スケジュール設定、ログ・スクリーンショット診断、5 形式のデータエクスポートに対応しています。

Claude Code、Cursor、Codex、Antigravity、Gemini CLI、VS Code、Windsurf、OpenClaw などのコーディングエージェントをお使いの場合は、公式 Agent Skills もあわせてインストールできます。

```bash
npx skills add octoparse/agent-skills
```

## ホスト型サーバー

Streamable HTTP エンドポイント:

```text
https://mcp.octoparse.com
```

- **トランスポート:** Streamable HTTP（`Mcp-Session-Id` によるセッション管理）
- **レート制限:** OAuth 2.1・API キー認証ともに 300 リクエスト / 分
- **Data Hub Apps:** 従量課金型の Data Hub Apps は別エンドポイント（`https://mcp-v2.octoparse.com`）で提供されています（[Data Hub MCP](https://docs.octoparse.com/en/datahub/mcp-capabilities)）。

## 認証方法

- **OAuth 2.1（対話型クライアント推奨）:** ブラウザで Octoparse アカウントにサインインして認可します。API キーは不要です。
- **API キー（CLI・自動化向け）:** Octoparse API v2 と同じ `op_sk_...` キーを **`Authorization: Bearer YOUR_API_KEY`** ヘッダーで送信します（`x-api-key` ではありません）。API キーは [Octoparse API Keys コンソール](https://www.octoparse.com/console/open-platform/api-keys) から発行できます。

API キーや OAuth トークンを Git、ログ、スクリーンショット、公開 Issue に含めないでください。

## クイックスタート

### Claude Code

```bash
claude mcp add --transport http octoparse https://mcp.octoparse.com
```

追加後、`/mcp` から **octoparse** を選択して OAuth 2.1 で認証してください（API キー認証を使う場合は `--header "Authorization: Bearer YOUR_API_KEY"` を指定）。

### Codex

```bash
codex mcp add octoparse --url https://mcp.octoparse.com
codex mcp login octoparse
```

### 汎用 Streamable HTTP JSON 設定（Cursor / Antigravity / Windsurf / Gemini CLI / Cline）

```json
{
  "mcpServers": {
    "octoparse": {
      "type": "http",
      "url": "https://mcp.octoparse.com",
      "headers": {
        "Authorization": "Bearer YOUR_API_KEY"
      }
    }
  }
}
```

OAuth 2.1 を使う場合は `"headers"` を省略してください（VS Code では `"mcpServers"` の代わりに `"servers"` を使用します）。

### Web / モバイルアプリ（ChatGPT / Gemini / Claude / Grok）

各アプリのリモート MCP / Connector 設定で `https://mcp.octoparse.com` を追加し、OAuth 2.1 で連携します。

- **ChatGPT:** Plugins、Add、Add custom MCP server
- **Gemini:** Customize、Connectors、+ Custom、Cloud MCP
- **Claude:** Settings、Connectors、Add Connector
- **Grok:** Connect Apps（`grok.com/connectors`）、Add a custom connector

各クライアントの詳細手順は [公式 MCP ガイド](https://docs.octoparse.com/ja/mcp) をご覧ください。

## 利用可能なツール（全 17 ツール）

- **テンプレート（3 ツール）:** `search_templates`、`get_template`、`create_template_scraper`
- **Cloud Agent（5 ツール）:** `create_agent_scraper`（Build & Run）、`create_agent_data_task`（Quick Run）、`send_agent_message`、`get_agent_progress`、`cancel_agent_run`
- **タスク・クラウド実行管理（8 ツール）:** `list_tasks`、`get_scraper`、`update_scraper`（スケジュール・クラウド設定・Python 入力更新）、`start_cloud_run`、`stop_cloud_run`、`list_cloud_runs`、`list_cloud_run_subtasks`、`get_cloud_run_diagnostics`（ログと最大 10 枚のスクリーンショット取得）
- **データ取得・エクスポート（1 ツール）:** `get_data`（インライン取得および `Excel` / `CSV` / `JSON` / `XML` / `HTML` 非同期エクスポート）

## プランと要件

Free プランを含むすべての Octoparse アカウントで MCP に接続できます。

- **Free（$0）:** 月間 2,000 行（1 回の実行あたり最大 100 行）＋ Cloud Agent 初回トライアル枠
- **Basic（$19/月）:** 月間 10,000 行（1 回あたりの上限なし）
- **Standard（年額換算 $69/月）以上:** 月間行数無制限・クラウドスケジュール実行に対応

最新料金は [料金ページ](https://www.octoparse.com/pricing) および [Credits and plans](https://docs.octoparse.com/en/ai-assistant/credits-and-plans) をご確認ください。

## リソース

- [公式 MCP ドキュメント（日本語）](https://docs.octoparse.com/ja/mcp) / [English](https://docs.octoparse.com/en/mcp)
- [Octoparse Agent Skills](https://github.com/octoparse/agent-skills)
- [Octoparse API v2 ドキュメント](https://docs.octoparse.com/en/api-reference/v2)
- [ヘルプセンター](https://helpcenter.octoparse.com)
- [support@octoparse.com](mailto:support@octoparse.com)
