# 01. プラグインの責務境界

> **Status**: Active
> **Related**: [design 01](../design/01-vp-contract-and-distribution.md)、[guide 03](../guide/03-host-support.md)、VP 本体 [AGENTS.md](https://github.com/chronista-club/vantage-point/blob/nightly/AGENTS.md)
> **対象**: `.claude-plugin/plugin.json`, `.codex-plugin/plugin.json`, `.mcp.json`, `hooks/`, `skills/`, `commands/`

## Abstract

`plugin-vantage-point` は、Claude Code・Codex 等の AI ホストに対して **Vantage Point（`vp`）への接続宣言（MCP）・セッション連携（hooks）・運用知識（skills / commands）** を単一正本として配布するプラグインである。`vp` バイナリ本体や GUI アプリの配布・実行ロジックは持たない。

## Motivation

Vantage Point は Rust 製の常駐デーモン（`vp-daemon`）と GPUI ネイティブ GUI（`vp-app`）から成るデスクトップ開発環境であり、バイナリは Homebrew Cask 等で OS 側へ導入する。一方、AI ホスト側には以下が別途必要になる:

1. `vp mcp` を stdio MCP サーバとしてホストへ宣言すること
2. セッション開始時に未読 wire 確認と lane 状態をコンテキストへ注入し、Claude Code では Mods（function hooks）で now-line・wire ack・diff board・daemon guard を自動化すること
3. `vp` のツール・語彙・`dev-flow` 運用・セッション命名補助を、ホスト横断の共有 `skills/` として提供すること

これらをバイナリ配布から切り離し、ホスト間の差異（manifest 形式・hooks スキーマ）を吸収する層として本プラグインを定義する。

## Scope

### In（本プラグインが持つもの）

| 資材 | パス | 役割 |
|---|---|---|
| ホスト別 manifest | `.claude-plugin/plugin.json`<br>`.codex-plugin/plugin.json` | プラグイン名・版・配布メタデータ。Codex は `skills` / `mcpServers` / `hooks`（`./hooks/codex-hooks.json`）を明示指定 |
| MCP サーバ宣言 | `.mcp.json` | `vantage-point` サーバとして `vp mcp`（stdio JSON-RPC）を宣言 |
| Command hooks | `hooks/hooks.json`<br>`hooks/codex-hooks.json`<br>`hooks/scripts/lane-status.sh` | `SessionStart` で `vp wire hook-check` と `lane-status.sh`（`vp lane ls` 出力のコンテキスト注入。Claude / Codex 向け `hookSpecificOutput` と Antigravity 向け `injectSteps` の両方に対応）を実行 |
| Claude Mods | `hooks/vp-mod.ts` | Claude Code 専用 function hooks（`CLAUDE_CODE_ENABLE_FUNCTION_HOOKS=1` かつ VP lane 内でのみ動作）。`vp now` 自動化・wire nudge 自動 recv/ack・diff → board 投影・daemon guard を担う |
| Commands | `commands/rename.md` | `/vantage-point:rename`（共有 `rename-session` skill への委譲入口） |
| Skills | `skills/vantage-point/`<br>`skills/dev-flow/`<br>`skills/rename-session/` | MCP ツール一覧と語彙、並列開発フロー、LM Studio ベースのスタンドアロン手動命名補助 |

### Out（本プラグインが持たないもの）

- **`vp` バイナリ・`vp-daemon`・`vp-app` の実装と配布**: [chronista-club/vantage-point](https://github.com/chronista-club/vantage-point) および Homebrew Cask（`chronista-club/tap/vantage-point`）が正本。
- **ブランチ運用・Living Documentation・単一 repo 衛生診断の規約**: `chronista-style` プラグイン（`branch-step` / `spec-design-guide` / `parallel-dev` / `codeflow`）が正本。本プラグインには写経せず参照にとどめる。
- **記憶ストア（`creo-memories`）および品質レビューロール（`team-bucciarati`）の仕様**: 各プラグインが正本。
- **MIDI 物理ポートの所有と Lease 調停**: `lnx-server` および `vp-daemon` / `creo-ui-inspector` が正本。

## Requirements

### REQ-PLUGIN-001: ホスト共通正本と manifest 同期
- `.claude-plugin/plugin.json` と `.codex-plugin/plugin.json` の共通メタデータ（`name` / `description` / `version` / `author` / `repository` / `keywords` / `license` / `homepage`）および全 `skills/*/SKILL.md` の `metadata.version` は常に一致する（`tests/test_distribution.py` で検証）。
- Codex は `hooks.json` の `modules` フィールドを `deny_unknown_fields` で拒否するため、`hooks/codex-hooks.json` に command hooks のみを分離し、`hooks` オブジェクトの中身は `hooks/hooks.json` と同一に保つ。

### REQ-PLUGIN-002: Fail-open な SessionStart hooks
- `vp` が PATH に無い環境、lane が 0 件の環境、または不正な JSON 入力では、`lane-status.sh` と `vp wire hook-check` はセッション起動を妨げずに静かに終了する（`tests/test_hooks.py` で検証）。
- `lane-status.sh` は入力 JSON の `cwd`（Antigravity は `workspacePaths[0]` も受理）へ移動してから `vp lane ls` を評価し、出力を JSON エンコーダで安全にエスケープする。

### REQ-PLUGIN-003: 安全な daemon guard と VP 外無害性
- `hooks/vp-mod.ts` は `VP_REPO` / `VP_LANE` が揃った VP lane 内でのみ動作し、VP 外のセッションでは何もしない。
- lane 内から daemon を停止・再起動するコマンドは deny し、`mise run app:swap:detached` または `VP_SWAP_RESTART_DAEMON=1 mise run app:swap:detached` の完全一致のみを例外として許可する（`tests/daemon-guard.test.ts` で検証）。

### REQ-PLUGIN-004: 参照整合性
- `README.md`・`docs/`・`skills/`・`commands/` 内のローカル相対リンクはすべて実在ファイルを指すこと（`tests/test_distribution.py` で検証）。
- `skills/` は各セッションで常駐読み込みされるため簡潔さを保ち、詳細な契約・設計は `docs/` に分離する。

## Status log

- 2026-12-18: Living Documentation 整備として初版作成（Active）。VP `nightly` `a7ac800a` / `vp 0.110.0` 実物と照合。
