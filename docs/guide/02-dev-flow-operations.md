# 02. `dev-flow` 並列開発運用

> **Status**: Active
> **Related**: [spec 01](../spec/01-plugin-scope.md)、[design 01](../design/01-vp-contract-and-distribution.md)、[guide 01](01-quickstart.md)、[`skills/dev-flow/SKILL.md`](../../skills/dev-flow/SKILL.md)

## Overview

VP の並列 lane・`wire` 配送・`vp flow classify` と、`chronista-style` の `branch-step` を組み合わせた並列開発の運用ガイド。ブランチ命名規約の細則は `chronista-style` の `branch-step` スキル、VP 側の実装細則は VP 本体 `AGENTS.md` と `docs/guide/messaging.md` を正本とする。

## Prerequisites

- [guide 01](01-quickstart.md) の導入が完了していること
- 対象 repo に `branch-step` が導入済みであること（`git next` / `git board` / `git sweep` を利用）

## Usage

### 1. 並列開発フロー（`dev-flow` × `branch-step` × 段分類）

- **Lead lane** は `nightly`（開発 trunk）に立ち、構想・handoff・PR レビュー・merge・リリースを担う（`lead` という名前のブランチは作らない）。
- **Sub lane** は `<repo>/.vp/lanes/<slug>` に worktree を置き、`wip/<slug>` で作業する。
  - engine 付きで委譲する標準入口は `flow_handoff` / `vp flow handoff`（worktree 作成 + `wire_send` + nudge を atomic 実行）。
  - engine を自動起動しない軽量 worktree が欲しい場合は `vp lane new <slug>` を使う（VP `design 96 §4`）。
- **出荷時の段分類**: handoff 時に書く `段: A | B | C | 調査` は初期目安。PR を出す前に必ず実物 diff を `vp flow classify --format json` で分類し、その段に従って自己レビュー・PR 種別（A/B は Ready、C は Draft）・merge 権限（A/B は lead、C はユーザー可否）を決める。分類取得の失敗を A 扱いしてはならない。
- **PR 本文のフッター**: `Memory:` と `Tier:` は冒頭ではなく最下部に `---` 区切りのフッターとして置く。
- **merge 後の回収**: `gh pr merge --squash --delete-branch` の後、`vp lane cleanup`・`vp tidy --apply`・`git sweep --apply` で worktree と不要ブランチを畳む。

```mermaid
flowchart TD
    subgraph LEAD["Lead Lane (nightly · 開発起点)"]
        P1["Phase 1–3: Spark → Conception → GO\ncreate_todo + docs/ Draft"]
        P4["Phase 4: flow_handoff / vp flow handoff\n.vp/lanes/slug + wip/slug + wire_send + nudge"]
        P4_LW["軽量 worktree 経路 (engine なし)\nvp lane new slug / git worktree add"]
        P1 --> P4
        P1 -. "補助・小タスク" .-> P4_LW
    end

    subgraph SUB["Sub Lane (.vp/lanes/slug · wip/slug)"]
        IMPL["実装・TDD・gate 検証\n進捗監視: vp flow progress\n相談: question / needs_user wire"]
        CLASSIFY{"vp flow classify --format json\n実物 diff で段を判定\n(取得失敗は A 扱いせず解消)"}
        IMPL --> CLASSIFY

        TA["段 A: 直し\ndocs / test のみ or\n実装 1 file かつ 80 行以下\n自己レビュー: なし (gate + claims)"]
        TB["段 B: 機能\n複数 file / 新挙動 / UI\n自己レビュー: moody-blues\nCOMMIT READY まで収束"]
        TC["段 C: 危ないもの\n危険パス or 実装 6 files+ / 300 行超\n自己レビュー: santa\nmoody-blues × sticky-fingers 両 PASS"]

        CLASSIFY -- "Tier A" --> TA
        CLASSIFY -- "Tier B" --> TB
        CLASSIFY -- "Tier C" --> TC

        NEXT_READY["git next\nreview/slug へ昇格\nReady PR (base: nightly)\n最下部フッター: Memory / Tier"]
        NEXT_DRAFT["git next\nreview/slug へ昇格\nDraft PR (base: nightly)\n最下部フッター: Memory / Tier"]

        TA --> NEXT_READY
        TB --> NEXT_READY
        TC --> NEXT_DRAFT
    end

    subgraph SHIP["Phase 6: 統合・Merge・回収 (Lead)"]
        LEAD_REV_AB["Lead レビュー + CI 緑"]
        LEAD_REV_C["Lead レビュー → Ready 化\nneeds_user でユーザー可否確認"]
        MERGE["gh pr merge --squash --delete-branch"]
        CLEAN["畳み & 回収\nvp lane cleanup / vp tidy --apply\ngit sweep --apply · complete_todo"]

        NEXT_READY --> LEAD_REV_AB --> MERGE
        NEXT_DRAFT --> LEAD_REV_C --> MERGE
        MERGE --> CLEAN
    end

    subgraph SPIKE["調査・実験（PR を出さない）"]
        SP["spike/slug (ローカル専用)\ngit drop で削除 / git keep で exp/slug"]
    end

    P4 --> IMPL
    P4_LW --> IMPL
    P1 -. "調査のみ" .-> SP
```

### 2. `wire` 配送と `needs_user` 状態遷移

- **2 層ネイティブ配送**（VP `design 93`）:
  - **第 1 層（Push）**: daemon の単一送信境界 `normalize_wire_body` が `kind` / `category` の取り違えを救済し、完了同義語（`completion` / `done` / `ready`）を `complete` に統一し、アクション要求 `kind` 8 種（`task` / `complete` / `question` / `needs_user` / `request` / `approve` / `modify` / `clarify`）を必ず `category: "command"` へ昇格する。`event` / `state` / `data` / `log` の非アクション通知は再掲示しない。
  - **第 2 層（Pull）**: Chat 送信時（root session のみ、500ms fail-open）に未読 wire / delegation を `<system-reminder>` で合流し、UI / Replay 境界で透過除去する。
- **cursor と ack の独立性**: `wire_recv` は `local_seq` cursor を進めるだけで処理済み（ack）にならない。未 ack の `command` は `delivery_actor` が再掲示し続けるため、**実処理を終えてから `wire_ack`** する。
- **`needs_user` の扱い**: AI 同士では代答できないユーザー本人の判断が必要なときだけ `body.kind = "needs_user"` を送る。未 ack の間 `flow_state` は `awaiting_user`（sidebar に `needs-you` 表示）となり、受信側は**ユーザー本人の回答を relay してから `wire_ack`** する。

#### A. 2 層ネイティブ配送（`command` vs `event`）

```mermaid
flowchart LR
    SEND["送信入口\nMCP wire_send / CLI vp wire send\n(省略時 category = command)"]
    NORM["第 1 層: normalize_wire_body\n・kind/category 取り違え救済\n・完了同義語 → complete\n・アクション kind 8 種 → command 昇格"]
    STORE[("WiremsgStore\nEmbedded SurrealDB\n・agent_cursor (local_seq)\n・wire_acks 台帳 (独立)")]

    SEND --> NORM --> STORE

    STORE -- "category = command\n(task / question / needs_user /\ncomplete / approve / modify /\nclarify / request)" --> PUSH["delivery_actor (Push)\n未 ack の間 nudge 再掲示\n(TUI: PTY / Chat: engine 注入)"]
    STORE -- "category = event / state /\ndata / log (非アクション)" --> SILENT["静かな蓄積\nfire-and-forget (再掲示なし)\nwire_recv / wire_inbox で参照"]

    PUSH --> RECV["受信側処理\n1. wire_recv (cursor 前進)\n2. 実処理 / 回答 relay\n3. wire_ack (処理後に打つ)"]
    PULL["第 2 層: Chat 送信時 Pull 合流\nroot session のみ 500ms fail-open\nsystem-reminder 注入 → UI/Replay で透過除去"] -. "取りこぼし保険" .-> RECV
    STORE -. "unread-count / delegation" .-> PULL
```

#### B. `dev-flow` 6 状態遷移 & `needs_user` → `awaiting_user`

```mermaid
stateDiagram-v2
    [*] --> idle : lane 起動済 (task 未受領)
    idle --> working : task wire (command)

    working --> hitl_pending : question wire\n(Lead が判断できる相談)
    hitl_pending --> working : approve / modify / clarify wire\n(control 再 surrender)

    working --> awaiting_user : needs_user wire (command)\nAI で代答不可・ユーザー本人待ち
    awaiting_user --> awaiting_user : 未 ack の間は\nsidebar に needs-you 表示継続
    awaiting_user --> working : ユーザー回答を relay →\n受信側が wire_ack

    working --> completed : complete wire\n(completion / done / ready も同義)
    completed --> [*] : PR review → merge

    working --> stuck : dirty あり + commit なし\n(介入候補)
    stuck --> working : 介入・commit 進行
```

### 3. Chains（`vp chain`）と横断整理（`vp tidy`）

- **標準 Chains の導入**: `vp chain init` で repo 構成（`auto` / `rust` / `node` / `minimal`）に合わせた `check` / `test` / `ship:gate` / `sync` / `tidy` の `.luau` 雛形を `scripts/chains/`（既定）へ書き出し `.vp.kdl` に登録する。
- **隔離実行と Reborn 承認ゲート**: `vp chain run <id> --notify` で隔離 worker を起動し、`vp chain status` / `vp chain logs` または R-Peek `Chains` タブで進捗を追う。`tidy` 等で対象が見つかった場合は `reborn_exit = 75` で `Reborn` 一時停止に入り、確認後に `vp chain resume <run_id>` で続行する。
- **repo 横断の整理**: `vp tidy` は既定 dry-run で `.vp/` の規約外ファイル・孤児 worktree・回収可能 lane・scratch 期限切れ・`chronista-style` の `repo-hygiene` / `git sweep` 候補を横断表示し、`vp tidy --apply` で安全に回収・退避する（規約外ファイルは消さず `<scratch>/<repo>/legacy-vp/<timestamp>/` へ退避）。

## Troubleshooting

| 症状 | 対処 |
|---|---|
| `vp flow classify` が失敗する | 基準 ref（`.vp/sub-files.kdl` の `base-ref` または `origin/HEAD`）と git 状態を確認し、原因を解消してから出荷する（A 扱いしない） |
| `flow_state` が `awaiting_user` から戻らない | `needs_user` メッセージに対して回答 relay 後の `wire_ack` が漏れている |
| `vp tidy --apply` で lane 回収が保留される | `vp-daemon` 未接続時は稼働中 lane 保護のため回収と sweep を保留する。daemon 起動後に再実行する |

## Status log

- 2026-12-18: Living Documentation 整備として初版作成（Active）。VP `nightly` `a7ac800a` / `vp 0.110.0` と照合。
