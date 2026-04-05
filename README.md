# JAVIS Showcase

**JAVIS v2.0 — AI Agent Builder & Orchestrator** の配布・紹介サイト。

🌐 **Live Site**: https://jgisup-dev.github.io/javis-showcase/
📦 **Direct Download**: [`javis.zip`](javis.zip)

---

## JAVIS とは

Claude Code 上で動作するメタエージェント。2 つの役割を持ちます:

1. **Builder** — 要件のヒアリングから設計書・ファイル生成まで、Claude Code エージェントを丸ごと自動生成（`/create-agent`）
2. **Orchestrator** — `claude-peers-mcp` 経由で生成済みの独立エージェント群を Hub-and-spoke で指揮（`/orchestrate`、`/delegate`、`/broadcast`）

v2.0 で以下を追加しました:

- **claude-peers-mcp 統合** による複数エージェントの司令塔機能
- **generation-critic** subagent（Phase 4.5 生成物レビュー）
- **task-decomposer / result-synthesizer** subagents（orchestration 品質ゲート、opus）
- **ADR 5 本 + 5 原則 + 防御 4 層** のセキュリティモデル
- **22 項目の permissions.deny** + **prompt injection 防御**
- **dogfooding 遵守** — JAVIS 自身が生成対象に課すルールを自分で守る

## 要件

- [Bun](https://bun.sh/) — claude-peers-mcp の実行環境
- Claude Code v2.1.80+ — [https://claude.com/code](https://claude.com/code)
- claude.ai ログイン — channels protocol が API key 認証では動かないため

## Quick Start

詳細は [サイトの Setup Guide](https://jgisup-dev.github.io/javis-showcase/#setup) を参照。要点だけ:

```bash
# 1. claude-peers-mcp を clone & install
git clone https://github.com/louislva/claude-peers-mcp.git ~/claude-peers-mcp
cd ~/claude-peers-mcp && bun install

# 2. user scope で MCP 登録
claude mcp add --scope user --transport stdio claude-peers \
  -- bun /Users/$(whoami)/claude-peers-mcp/server.ts

# 3. JAVIS ダウンロード & 展開
curl -LO https://jgisup-dev.github.io/javis-showcase/javis.zip
unzip javis.zip -d ~/Desktop/

# 4. .mcp.json のパスを自身の環境に合わせる
# ~/Desktop/javis/.mcp.json の args[0] を自分の clone 先絶対パスに書き換え

# 5. 起動
cd ~/Desktop/javis
claude --dangerously-load-development-channels server:claude-peers

# 起動後
/peer-status     # 動作確認
/create-agent    # Builder モード
/orchestrate     # Orchestrator モード
```

## サイトの構成

本リポジトリは GitHub Pages で自動デプロイされる静的サイトです。

```
javis-showcase/
├── index.html             # サイト本体（単一 HTML + インライン CSS/JS）
├── javis.zip              # 配布用 Javis アーカイブ（v2.0）
├── README.md              # このファイル
└── .github/workflows/
    └── pages.yml          # GitHub Pages デプロイ
```

`main` ブランチへの push で自動的に Pages にデプロイされます。

## 配布物の中身（javis.zip）

```
javis/
├── CLAUDE.md                              # Builder + Orchestrator 宣言
├── .mcp.json                              # claude-peers project scope
├── .claude/
│   ├── settings.json                      # deny 22 項目 + peer tools allow
│   ├── rules/
│   │   ├── common-rules.md                # dogfooding 自家注入
│   │   ├── javis-rules.md                 # builder + orchestrator 共通
│   │   └── orchestration-rules.md         # ADR 5 + 原則 5 + 防御 4
│   ├── agents/
│   │   ├── design-critic.md               # 設計書レビュー (sonnet)
│   │   ├── generation-critic.md           # 生成物レビュー (sonnet)
│   │   ├── task-decomposer.md             # ゴール分解 (opus)
│   │   └── result-synthesizer.md          # 結果統合 (opus)
│   └── skills/
│       ├── create-agent/                  # Builder 本丸
│       ├── update-knowledge/              # Javis 自身の references 更新
│       ├── peer-status/                   # peer pool 4 分類
│       ├── peer-resolve/                  # alias → peer_id
│       ├── delegate/                      # 単一委任
│       ├── broadcast/                     # 並列問い合わせ
│       ├── orchestrate/                   # 高次司令塔 (7 Phase)
│       ├── list-agents/                   # registry ↔ peer 同期
│       └── wake-agent/                    # dormant 起動案内
├── registry/REGISTRY.md                   # peer manifest (テーブル v2)
└── templates/                             # 生成対象への配布元
    ├── common-rules.md
    └── growth-kit/
```

## 関連プロジェクト

- [**claude-peers-mcp**](https://github.com/louislva/claude-peers-mcp) — 複数の Claude Code インスタンス間通信用 MCP サーバー。JAVIS v2.0 の orchestrator 機能の基盤
- [**Claude Code**](https://docs.claude.com/en/docs/claude-code/overview) — Anthropic 公式の CLI エージェント

## ライセンス

本リポジトリのコードとコンテンツは、該当するオープンソースライセンスに従います。
`claude-peers-mcp` は [@louislva](https://github.com/louislva) の作品です（別リポジトリ）。

## フィードバック

- バグや改善提案は Issue で
- 実運用での失敗パターンは各自の `~/Desktop/javis/.claude/skills/create-agent/references/failure-modes.md` に追記推奨

---

**Built with Claude Code · Powered by Anthropic**
