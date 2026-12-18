# plugin-vantage-point Documentation

Claude Code / Codex 等の AI ホストへ Vantage Point（`vp`）の MCP 宣言・hooks・skills・commands を届ける共有プラグインの Living Documentation。

- 仕様（What & Why）は `spec/`、設計（How・契約）は `design/`、使い方（Usage）は `guide/` に置く（規律の正本: `chronista-style` の `spec-design-guide` スキル）。
- status は `Draft | Active` の 2 値のみ。役目を終えた文書は working tree に残さず `git rm` する。
- Vantage Point 本体のアーキテクチャ・CLI・GUI 実装の細則はここに複写せず、[chronista-club/vantage-point](https://github.com/chronista-club/vantage-point) の `AGENTS.md` と `docs/README.md` を正本として参照する。

## Spec — 仕様（What & Why）

| 文書 | 内容 | Status |
|---|---|---|
| [01-plugin-scope.md](spec/01-plugin-scope.md) | プラグインの責務境界（MCP 宣言・hooks・skills・commands・ホスト対応） | Active |

## Design — 設計（How・契約）

| 文書 | 内容 | Status |
|---|---|---|
| [01-vp-contract-and-distribution.md](design/01-vp-contract-and-distribution.md) | VP 本体との契約・配布境界・GUI 構成要約・Hooks / Mods 設計・Bokka との役割分担 | Active |
| [diagrams/README.md](design/diagrams/README.md) | 構成図（`.drawio` 正本 + SVG、① システム全体像 & 配布境界 / ④ コントローラ棲み分け & Inspect Rack） | Active |

## Guide — ガイド（Usage）

| 文書 | 内容 | Status |
|---|---|---|
| [01-quickstart.md](guide/01-quickstart.md) | 導入・Quick Start・基本コマンド・セッション命名の使い分け | Active |
| [02-dev-flow-operations.md](guide/02-dev-flow-operations.md) | `dev-flow` × `branch-step` × `vp flow classify`・`wire` 配送・`vp tidy` / `vp chain` 運用 | Active |
| [03-host-support.md](guide/03-host-support.md) | ホスト対応（Claude Code / Codex / Antigravity / Grok CLI）・Claude Mods・配布検証 | Active |

## 関連正本（外部リポジトリ）

- **Vantage Point 本体**: [chronista-club/vantage-point](https://github.com/chronista-club/vantage-point)（`AGENTS.md` / `docs/README.md`）
- **プラグインカタログ**: [chronista-club/chronista-plugins](https://github.com/chronista-club/chronista-plugins)
- **開発フロー・ブランチ・Living Doc 規約**: `chronista-style` プラグイン（`codeflow` / `branch-step` / `spec-design-guide` / `parallel-dev`）
