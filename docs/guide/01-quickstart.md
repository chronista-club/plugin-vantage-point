# 01. 導入と Quick Start

> **Status**: Active
> **Related**: [spec 01](../spec/01-plugin-scope.md)、[design 01](../design/01-vp-contract-and-distribution.md)、[guide 02](02-dev-flow-operations.md)、[guide 03](03-host-support.md)

## Overview

Vantage Point 本体（`vp` CLI / `vp-daemon` / `vp-app`）と本プラグインを導入し、AI ホストから board・lane・wire・dev-flow・Chains を利用するまでの手順。

## Prerequisites

1. **Vantage Point 本体（`vp`）が PATH にあること**

   ```bash
   brew install --cask chronista-club/tap/vantage-point
   vp --version
   ```

   > `vp` が PATH に無いと、プラグインを有効にしても MCP 接続エラーになります。本体配布（Homebrew Cask）とプラグイン配布は別レイヤーです（[design 01](../design/01-vp-contract-and-distribution.md)）。

2. **Python 3**（`SessionStart` hook の `hooks/scripts/lane-status.sh` がイベント JSON の解析・安全なエスケープに使用）

## Installation

### Claude Code

```bash
/plugin marketplace add chronista-club/chronista-plugins
claude plugin install vantage-point@chronista-plugins
```

### Codex

カタログ登録後、プラグインを追加し `/hooks` で `hooks/codex-hooks.json` を trust する（詳細は [guide 03](03-host-support.md)）:

```bash
codex plugin add vantage-point@chronista-plugins
```

## Usage

### 1. GUI の起動と基本確認

```bash
# vp-app (GPUI ネイティブ GUI) を起動（daemon 未起動なら自動起動）
vp app start

# 稼働中の repo 一覧を確認
vp ps
```

repo runtime が未起動でも、AI ホストから `mcp__vantage-point__*` ツールを呼ぶと自動起動します。

### 2. 並列タスクの handoff と監視

```bash
# Sub lane 作成 + task_spec 送信 + nudge を atomic 実行
vp flow handoff feat-api --task-spec task.md --mode auto

# 全 lane の git 状態・未読 wire・flow_state・実物 diff 段を一望
vp flow progress --format table

# 出荷前に実物 diff の段（A / B / C）を分類（daemon 不要）
vp flow classify --format json
```

### 3. 軽量 worktree・Chains・横断整理

```bash
# engine を自動起動しない軽量 worktree（.vp/lanes/<slug>、既定 wip/<slug>）
vp lane new quick-fix

# 定番 Chains（check / test / ship:gate / sync / tidy）の雛形を書き出す
vp chain init --dry-run
vp chain init
vp chain run check

# 登録 repo 横断の整理整頓（既定は dry-run、--apply で回収）
vp tidy
vp tidy --apply
```

### 4. セッションの日本語命名

- **VP 配下の通常運用（推奨）**: VP 本体の歩荷くん（`vp-bokka` / `Bokka Base`）が国産 PLaMo 常駐ローカル推論で自動命名・話題追従します。手動で今すぐ自動命名したいときは `vp lane rename --auto`、状態確認は `vp bokka status` / `vp bokka role` を使います。
- **VP 非管理の単独セッション / Bokka 未稼働時**: `/vantage-point:rename`（`skills/rename-session`）を使い、ローカル LM Studio（`http://localhost:1234`）から日本語タイトル候補を生成します。

### 5. `vp-app` の主な画面ショートカット（macOS）

| 操作 | ショートカット | 備考 |
|---|---|---|
| Board 開閉 | `⇧⌘B` | Win / Linux は `Ctrl+Shift+B` |
| Open in Terminal | `⇧⌘T` | Win / Linux は `Ctrl+Shift+T` |
| Lane Summary（旧 Observe、メガフォン） | `⇧⌘O` | 他セッションの保存記録を非起動で閲覧（`Ctrl+Shift+O`） |
| ピン留め Lane ジャンプ | `⌘1`〜`⌘8` | L-Peek 最上部の 1×8 ピンストリップ |
| R-Peek 開閉 / フォーカス巡回 | `⌘]` / `⌥⌘[`・`⌥⌘]` | Win / Linux は `Ctrl+]` / `Ctrl+Alt+PageUp`・`PageDown` |

## Troubleshooting

| 症状 | 原因・対処 |
|---|---|
| MCP `vantage-point` が接続エラーになる | `which vp` で PATH を確認し、未導入なら Homebrew Cask で導入する |
| Codex で hooks が読まれない | `.codex-plugin/plugin.json` が `./hooks/codex-hooks.json` を指しているか確認し、`/hooks` で trust を更新する |
| `vp lane new` で AI agent が起動しない | 仕様（軽量 worktree、VP `design 96 §4`）。agent 付きで立てる場合は GUI `+` または `vp flow handoff` / MCP `add_sub` を使う |
| `ROTO` / `LPD8` を `Devices` で ON にできない | 仕様（Inspect 専用）。R-Peek `Inspect` の `[● Live]` で自動 Lease する。旧設定で VP が握っている場合は `Devices` カードの解放ボタンから移す |
| `command` wire が何度も nudge される | `wire_recv` は受信のみで処理済みにならない。処理後に `wire_ack` を呼ぶ |

## Status log

- 2026-12-18: Living Documentation 整備として初版作成（Active）。VP `vp 0.110.0` 実物確認済み。
