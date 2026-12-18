# 03. ホスト対応と配布検証

> **Status**: Active
> **Related**: [spec 01](../spec/01-plugin-scope.md)、[design 01](../design/01-vp-contract-and-distribution.md)、[guide 01](01-quickstart.md)
> **対象**: `.claude-plugin/plugin.json`, `.codex-plugin/plugin.json`, `.mcp.json`, `hooks/hooks.json`, `hooks/codex-hooks.json`, `hooks/vp-mod.ts`, `hooks/scripts/lane-status.sh`, `tests/`

## Overview

`plugin-vantage-point` が正本。旧 `claude-plugin-*` は凍結した参照元。Claude Code・Codex・Antigravity・Grok CLI への対応範囲、ホスト固有の hooks 制約、および検証手順をまとめる。

## ホスト別対応マトリクス

| ホスト | 入口 | hooks / MCP の扱い | 確認範囲 |
|---|---|---|---|
| **Claude Code** | `.claude-plugin/plugin.json` | `.mcp.json`、`hooks/hooks.json`（command hooks + Mods `hooks/vp-mod.ts`） | 構造検証・共通テスト・`bun test` / `tsc`（Mods は `CLAUDE_CODE_ENABLE_FUNCTION_HOOKS=1`、2.1.274 で実測） |
| **Codex** | `.codex-plugin/plugin.json`（`hooks` → `hooks/codex-hooks.json`） | `.mcp.json`、command hooks のみ（`modules` なし） | 共通 skills・command hooks・構造検証（codex 0.159.2 で hooks 読み込みを実走確認） |
| **Antigravity (`agy`)** | 共有 `skills/`・`hooks/scripts/lane-status.sh` | `lane-status.sh` が `hookEventName` / `conversationId` / `workspacePaths` を検知し `injectSteps` 形式で応答 | `tests/test_hooks.py` で `injectSteps` 出力を検証済み |
| **Grok CLI** | Claude 互換形式 | `modules` の扱いは未確認 | 実機確認待ち |

## ホスト固有の注意点

### Claude Mods と Codex `hooks.json` の分離

- `hooks/hooks.json` の `modules`（Claude Mods = TypeScript function hooks、`hooks/vp-mod.ts`）は **Claude Code 専用**で、`CLAUDE_CODE_ENABLE_FUNCTION_HOOKS=1` のときだけ読まれる。
- **Codex は `modules` を無視しない** — hooks.json パーサが `deny_unknown_fields`（`description` / `hooks` のみ）のため、`unknown field 'modules'` の parse issue になりそのファイルの hook がすべて読まれない（codex 0.159.2 で実測）。
- そのため Codex manifest の `hooks` に `./hooks/codex-hooks.json`（command hooks のみ）を指定している。Codex は manifest に `hooks` があればデフォルトの `hooks/hooks.json` を読まない。
- 両ファイルの `hooks` 部分は `tests/test_distribution.py` が同一であることを検査する。Codex 側の hook trust はファイルパス単位で鍵が変わるため、更新後は `/hooks` で再 trust が必要。

### SessionStart hook と MCP 認証

- `hooks/scripts/lane-status.sh` は入力 JSON の `cwd`（Antigravity は `workspacePaths[0]`）を使用し、Python 3 を利用する。無効な入力では何も出力せず exit 0 で終了する。
- MCP の認証・実行許可・接続はホスト側で設定する。

### detached swap の daemon guard

- `hooks/vp-mod.ts` は VP lane 内からの daemon 停止系 Bash を拒否し、`mise run app:swap:detached` または `VP_SWAP_RESTART_DAEMON=1 mise run app:swap:detached` を単独で完全一致実行した場合だけ許可する。
- 空白の正規化や部分一致は行わず、末尾改行・追加引数・シェル連結（`&&` / `;` / `|` / 改行）も拒否する。VP 本体側に対応する mise task が必要。

## 検証手順

CI（`.github/workflows/validate.yml`）と同じ検査をローカルで実行する:

```bash
python3 -m unittest discover -s tests -v
git ls-files '*.sh' -z | xargs -0 -r -n1 bash -n
bun test
bun run typecheck
```

Claude Mods のローカル試走と検証:

```bash
CLAUDE_CODE_ENABLE_FUNCTION_HOOKS=1 claude --plugin-dir ~/repos/plugin-vantage-point
VP_MOD_TRACE=/tmp/vp-mod.trace CLAUDE_CODE_ENABLE_FUNCTION_HOOKS=1 claude --plugin-dir ~/repos/plugin-vantage-point
claude plugin validate .
```

## 配布ルール

- 開発は `nightly`、安定配布は `main` + `vX.Y.Z` タグ。両 manifest の `version`・全 `skills/*/SKILL.md` の `metadata.version`・`CHANGELOG.md` を揃え、検証後に公開する。
- ZIP は `git archive` により追跡済みプラグイン資材のみから生成する。

## Status log

- 2026-09-06: 移植版の検証記録を `docs/host-support.md` に作成。
- 2026-10-01: Codex 向け `hooks/codex-hooks.json` 分離を反映。
- 2026-10-17: detached swap の daemon guard 例外仕様を追記。
- 2026-12-18: Living Documentation 整備に伴い `docs/guide/03-host-support.md` へ移動し、Antigravity (`agy`) 対応と最新検証手順を反映（Active）。
