---
name: dev-flow
description: VP の lane orchestration による並列開発フロー — Spark / Conception → GO → handoff
  → 並列追跡 → merge の 6 phase。「並列開発」「handoff」「lane」「並列 lane」「control surrender」「dev flow」「Sub」等のキーワードで
  invoke
metadata:
  version: "0.29.2"
  tags: dev-flow, orchestration, lane, memory-first, parallel-dev, handoff, control-surrender
---

## ホスト共通の読み方

このディレクトリが共有定義の正本。Claude Code は `.claude-plugin`、Codex は `.codex-plugin` から同じ skills を読む。Grok CLI は Claude 互換形式を対象とするが実機確認待ち。
本文中の `Agent`、`Bash`、`Read` や MCP の名前は Claude 表記の例。利用中のホストで提供された同等のツールを発見して使う。存在しないツール・モデル・実行結果を仮定しない。`${CLAUDE_PLUGIN_ROOT}` の資料パスは、この skill から辿れるプラグインルートに読み替える。

# VP Dev Flow — lane × wire × memory

> **AI ネイティブ開発フロー** — VP の lane（作業台）+ wire（郵便）+ creo memory（記憶）が揃ったことで物理的に成立した並列開発手法。chronista-style と統合した formalization。

## 起点

伝統的 dev = code 書く / PR / merge、spec は markdown / 議論は Slack / trail は git log で分散。VP × creo は **memory を背骨に、lane を実行体に、wire を transport にして** 1 つの orchestrated stream に統合します。

詳細仕様: creo memory `mem_1CbUUzvguCptQPU4eWTKHx`（本 skill の canonical reference）

---

## 中心原理 — lane は対等。役割は「control の所在」

**VP v0.56 で `LaneKind`（Conductor / Performer）は撤去されました**（doc 44 D4「lane 自身は役割状態を持たない」）。lane は全て対等な作業台であり、`lead` は *たまたま開発起点である* lane を指す**予約名**にすぎません（VP v0.83 で `main` → `lead`、#1191。旧 `conductor` / `root` / `main` は受理される）。対の語は **sub**。

これは dev-flow にとって破壊ではなく **純化**です。旧モデルは「Conductor という役割」と「control surrender という関係」を二重に持っていました。役割側が消えたことで、**control の所在だけが唯一の役割表現**になります。

```
❌ 旧: 「Conductor lane」と「Sub lane」という 2 種類の存在がいる
✅ 新: lane は全て対等。「今どの lane が control を握っているか」という関係だけがある
```

実務上の帰結:

- **orchestrate しているのは lane ではなく、その時点で control を握っている側** — lead lane が常に orchestrator とは限らない。Sub が別の lane に handoff することもできる
- **役割は固定されない** — control は surrender（手放す）と grab（握り直す）を繰り返す。それが orchestration そのもの
- **address に役割は現れない** — `<repo>/lane/lead` も `<repo>/lane/feat-api` も同じ形。`/sub/` セグメントは撤去済み（受理はされる）

> ⚠️ ただし `add_sub` / `flow_handoff` という **tool 名には Sub が残っています**。これは「新しい lane を作って仕事を渡す」という**動詞**であって、作られた lane が特別な種族になるわけではありません。

### lane と branch の対応 — lead ブランチは作らない

lane は「場所」、branch は「段」（branch-step）。lead は役割なので branch 名にはしません。`main` lane が git の `main` と同字で衝突したから `lead` に改名した（#1191）のであって、`lead` branch を作ればその衝突を再生産するだけです。

| 層 | 実体 | branch |
|---|---|---|
| lead lane | repo 本体の checkout + lead session | **`nightly`**（dev trunk）に立つ。commit より hearing / handoff / PR merge / release が仕事 |
| sub lane | `.vp/lanes/<slug>` worktree | **`wip/<slug>`**（省略時の既定、design 73）→ `review/<slug>` で PR、base = **origin/nightly** |
| 公開 | GitHub default | `main`（release 専用。hotfix だけ `hotfix/<slug>` で main へ） |

- sub は nightly から切る。`base` の既定は `.vp/sub-files.kdl` の `base-ref` → `origin/HEAD`。GitHub default が main の repo は `base-ref "nightly"` を書いておく
- **2B（worktree 物理箱の統一）**: `~/repos/` 直下には repo 本体だけを置く。VP あり環境では小タスクの軽量 worktree（`vp lane new`、engine 非起動）も sub lane も `.vp/lanes/<slug>` に一本化し、完了後は `git sweep --apply` または `delete_sub` / `vp lane cleanup` / `vp tidy --apply` で畳む
- **1A（`.vp/` 純化と揮発物の repo 外退避）**: `.vp/` に置くのは `lanes/`・`sub-files.kdl`・`chains/`・`tasks/` のみ（repo 共通設定は `.vp.kdl`）。検証ログ・スクショ・一時出力は repo 内や `.vp/` 直下へ置かず `~/.local/state/vp/scratch/<repo>/`（非 VP なら `/tmp/<repo>/`）へ出す
- **責務の境界**: ブランチ運用・Living Doc・単一 repo 衛生診断の規約正本は `chronista-style`（`git board` / `git sweep --json` / `repo-hygiene --json`）。VP は物理回収と複数 repo 横断の表示を担い、規約を二重実装しない
- lead session が自分で実験したいときは `spike/<slug>` を local で切る、または sub lane を 1 本増やす。常設の lead branch は「PR の無い WIP が nightly の横に溜まる場所」になる
- lead checkout の branch を切り替えるのは lead session だけ。sub の agent は自分の worktree の中だけで checkout する

---

## 5 つの principle

### 1. 起点 lane は Spark / Conception / orchestration の場

- `codeflow`（Spark → Conception → GO）で理解を揃え、分岐だけ聞く
- `council` で多角検証（4 voice 合議）
- GO でアクション（`creo-memories` の `todo`）を起票し、裁定の原文と経緯を memory に残す（API・系統・label の正本は `creo-memories` スキル。ここに複写しない）
- handoff + 進捗追跡 + 最終統合 / merge / `git sweep --apply`

### 2. handoff 先 lane は分解された task の実装主体

- lane-clone された worktree + そこに座る agent session の合成体
- **1 lane = 1 session ではない**（doc 46 P5）。session（slot）は 0..N 枚座れ、`vp lane slot-new` で増やせる。root session が **lane の代表**（wire の読み手 / pid / Dead 判定 / 省略時の解決先）を担う
- **auto mode**: spec を 1 回渡して自走、完了報告で初回 interaction
- **HITL mode**: 進捗 / blocker / 判断で thread 対話
- question wire が飛んだら自動的に HITL へ shift する escalation

### 3. wire は意思決定 + 状態の transport

- lane ↔ lane（同 repo / repo 跨ぎ）: 永続 inbox + thread（`reply_to` で chain）
- **store が真実、push は加速** — message は lane の箱に届く（配送不能な状態は存在しない）。送信境界で `kind`/`category` 正規化・アクション要求 8 種の `command` 自動昇格を行い、Chat 送信時にも root session へ未読合流する（2 層ネイティブ配送、VP `design 93`）
- 全 message 永続化、supersede / annotate で trail

### 4. What / How は repo の Living Doc、Why は creo-memories

- **本文（What / How）は repo の `docs/`**: `Draft | Active` の 2 値のみを置き、役目を終えた文書は working tree に残さず `git rm` で git log へ（正本: `chronista-style` の `spec-design-guide` スキル）
- **経緯と意思決定（Why）は `creo-memories`**: 裁定の原文・却下案・アクション（`todo`）・スレッドを永続化し、`supersedes` / `annotate` / `derivedFrom` で系譜を保持する（正本: `creo-memories` スキル）
- 他プラグインの仕様をここに複写しない（複写元が変わるたびにドリフトする）

### 5. control surrender awareness — 「手放してる / 手放してない」の見える化

lane が対等になった今、**これが唯一の役割表現**です:

- **control 手放してる**（autonomous） → その lane は自走中、介入なし
- **control 手放してない**（interactive） → reply 待ち or 対話進行中

`flow_progress` が 6 state FSM で server 側 derive します。orchestration とは「**どの lane から control を手放し、どこで握り直すか**」の判断連鎖のこと。

---

## control state machine（6 state、server が derive）

```
        ┌─ idle (⏸ = 起動済、task 未受領)
        │
        ▼ 「task」 wire
   working (🤖 auto-running = 作業中、介入なし)  ← control 手放してる
        │
        ├─→ hitl_pending (🤝 = 「question」 wire 送信、reply 待ち)  ← control 手放してない
        │        │ 「approve / modify / clarify」 wire
        │        ▼
        │   working  ← control 再 surrender
        │
        ├─→ awaiting_user (🙋 needs-you = 「needs_user」 wire、**ユーザ本人**の回答待ち)
        │        │ user 回答 → reply
        │        ▼
        │   working
        │
        └─→ completed (✅ = 「complete」 wire、review 待ち)  ← control が戻る
                │
                ▼ merge
            merged / closed
        │
   stuck (⚠ = dirty あり + commit なし、詰まってる可能性)  ← 介入候補
```

`awaiting_user` は `hitl_pending` と**別軸**です — 前者は「AI 同士では代答できないユーザ本人待ち」、後者は「orchestrator 側の reply 待ち」。

> **GUI 直通 HITL rail（VP v0.45+）**: mode `gui`（ChatView）の lane では、native `AskUserQuestion` / permission prompt / `ExitPlanMode` が **PromptCard / PermissionCard / PlanCard として直接ユーザーに届きます**（sidebar の needs-you も点灯）。wire の `needs_user` rail（上図）と**並存**する経路で、ユーザーが lane を開いていれば GUI で即答でき、開いていなくても sidebar 点灯で気付けます。

### derive の入口

`flow_progress`（MCP `mcp__vantage-point__flow_progress` / CLI `vp flow progress`）が各 lane に `flow_state` / `control_surrender` / `state_reason` / `last_state_transition_at` / `sub_status` / `unread_wire_count` を返します。read-only で cursor は触りません。

### wire msg `kind` taxonomy（state derivation の入力）

| kind | 向き | 意味 |
|---|---|---|
| `task` | orchestrator → 実装 lane | 初手 handoff spec |
| `question` | 実装 lane → orchestrator | 質問 / decision 依頼 |
| `needs_user` | 実装 lane → orchestrator | **ユーザ本人**の判断が要る（AI では代答不可）。未 ack で `awaiting_user` |
| `ack` | 実装 lane → orchestrator | 受領 / progress |
| `decision` | 実装 lane → orchestrator | 自己判断の表明 |
| `approve` / `modify` / `clarify` | orchestrator → 実装 lane | reply |
| `complete` | 実装 lane → orchestrator | 完了報告 |
| `request` | 実装 lane → orchestrator | action 依頼（dogfood 等） |

---

## workflow 6 phase

```
Phase 1: Spark（想起）           →  原文のまま memory に pack（spark スキル）
   ↓
Phase 2: Conception（構想・議論） →  調べる・話す・理解を書く・必要なら council
   ↓
Phase 3: GO + Spec / Design     →  アクション起票（create_todo）+ docs/ に Draft
   ↓
Phase 4: 分解 + handoff         →  flow_handoff（推奨）or lane new + wire_send + lane nudge
   ↓
Phase 5: 並列追跡               →  flow_progress (+ wire_inbox / wire_recv で詳細)
   ↓                                  ↑
   │                                  │ HITL escalation（question wire）
   ↓
Phase 6: 統合 + merge + 回収     →  PR review → squash merge → git sweep --apply → complete_todo → 学び
   │
   └→ learnings → Phase 1 へ feedback loop
```

各 phase が memory に stream で trail され、後の session が context-engine 経由で auto-load します。

---

## mode 選択基準

| mode | 条件 | 例 |
|---|---|---|
| **auto**（control 手放す） | spec 明確 / ambiguity 少 / test-driven / 既知 pattern | fmt fix、単純 refactor、docs update、schema migration boilerplate |
| **hitl**（control 握る、default） | 設計判断含む / spec 内 ambiguity / dogfood feedback 要 | 新 architecture、schema 設計、UX 判断、API 変更 |

**動的 shift trigger**:
- `question` wire → auto から HITL へ shift（control が戻る）
- `complete` wire → auto 完結（control が戻る、review へ）
- `approve` / `modify` / `clarify` wire → HITL から auto へ再 surrender

---

## agent engine の選択（v0.56+）

lane を作るとき `agent` param で engine を選べます:

| agent | 得意領域・用途の目安 |
|---|---|
| `claude` | **default**。UI / GPUI・WebView、複数クレート横断の機能開発（段 B / C）、Living Documentation（spec / design / guide）まで一気通貫で整える実装、設計美・責務分離レビュー（Moody Blues） |
| `codex` | 入出力契約・不変条件が明確な純粋ロジック・パーサー・状態機械・局所バグ特定（段 A / 調査）、および異種モデルによる敵対的検証（Sticky Fingers / セカンドオピニオン） |
| `agy` | Google Antigravity（Gemini）。検索・ロングコンテキストに強く、Lead オーケストレーションおよびコードベース横断調査・大局把握の主力 |
| `grok` | xAI Grok CLI を使いたいとき |
| `opencode` | opencode（model は opencode の config 側） |
| `muse` | Meta Muse Code（ACP / TUI） |
| `shell` | AI なしの素の作業台。**人間が駆る席**（wire の市民権は席に付くので `vp wire inbox` / `vp now` / board はフルに使える） |

### Subagent / Sub-lane 委譲と Usage バランシング（`mem_1ChjqQY4zNeeZKCLSUoNhu`）

VP daemon が自動更新する `~/.local/state/vp/usage-snapshot.json` の使用率（`used_pct`）を参照して委譲先を調整します:

- **Lead が `agy`（Argon / Gemini）のときの閾値判定**:
  - **自由裁量モード**（`gemini-5h < 60%` かつ通常時 `gemini-weekly < 60%`、リセット残り 24h 以内 `resets_at_ms - now_ms <= 86_400_000` は `< 85%`）: 内部 subagent（Neon 等、特に横断調査で強力）・`claude`・`codex` のどれを使うかは Lead の自由裁量。
  - **Gemini 温存モード**（上記の自由裁量条件を満たさない場合、`>= 60%` / リセット残り 24h 以内 `>= 85%`）: Gemini 枠は Lead 自身の対話・構想・最終判断に温存し、subagent / sub-lane の実働は **`claude`** と **`codex`** の 2 つに任せる。
- **Claude × Codex 残量バランサー**: `claude` (`weekly`) と `codex` (`weekly`) の `used_pct` で片方が `80%` 超に偏ってきたら、余裕のあるエンジンへ寄せる。
- **異種モデル交差レビュー**: 段 C の Santa レビュー等では、両エンジンが使える環境において実装側と別系統のエンジンを最低 1 体ぶつけることを推奨する（例: `claude` 実装なら Sticky Fingers 役に `codex`）。

**規律: engine は不変属性です。** 「engine を替える」という操作は存在しません — 会話の文脈は物理的に engine 間を移動できないからです。乗り換えたければ **隣に新しい lane を立てる**。

`model` param（claude の alias）は task 難度に合わせます: 機械的作業 = `sonnet` / 中核設計 = `opus`。省略時は VP config の `default-lane-model`、無記録なら engine 側の user 既定（claude なら `~/.claude` 設定）に委ねられます。

---

## tools（VP core セット）

| tool | layer | 用途 |
|---|---|---|
| `flow_handoff` / `vp flow handoff` | handoff | lane 作成 + `wire_send` + nudge を atomic（失敗時 rollback） |
| `flow_progress` / `vp flow progress` | state | 全 lane の git status + 未読 wire + `flow_state` / `control_surrender` / diff 段を集約 |
| `vp flow classify`（CLI） | tier | 実物 diff から出荷時の段（A / B / C）を判定（daemon 不要） |
| `add_sub`（MCP） / `vp lane new`（CLI） | lane 作成 | `add_sub` は worktree + agent spawn。**`vp lane new` は engine を自動起動しない軽量 worktree**（VP `design 96 §4`） |
| `wire_send` / `vp wire send` | message | thread 化 inter-agent msg（`reply_to` で chain、`body.category` で delivery policy） |
| `wire_recv` / `vp wire recv` | message | 未読取得（cursor 前進） |
| `wire_inbox` / `vp wire inbox` | message | 未読数だけ（cursor 不触り、P5 の軽量ポーリング向け） |
| `wire_ack` / `vp wire ack` | message | `category: command` の受領確認（**処理後**に打つ） |
| `list_lanes` / `vp lane ls --detail` | routing | lane 一覧 + `sub_status` / `mailbox_addresses` |
| `vp lane nudge`（**CLI のみ**） | nudge | lane の agent / shell に text + Enter を注入 |
| `chain` / `vp chain init\|run\|resume` | chain | 定番 Chains（`check`/`test`/`ship:gate`/`sync`/`tidy`、`reborn_exit = 75`）の初期化・隔離実行 |
| `vp tidy`（CLI） | hygiene | 登録 repo 横断の整理整頓（既定 dry-run、`--apply` で回収） |
| `show` / `update` / `read_board` | view | board に構想 / 進捗を可視化。**進捗表は `update` で 1 枚を書き換える** |
| `mcp__creo-memories__remember` | persist | memory trail（atlas + kind/label + supersedes） |
| `gh pr merge --auto --squash` | ship | CI 通過後に自動 merge |

**補助 primitive**（単発委譲、wire handoff と併用可）: `delegate` / `complete` / `respond` — async future 型。doer が `complete` で報告し、requester は spin-wait 不要。

---

## task の段 — handoff spec の頭に必ず書く（2026-10-17）

sub lane の権限は lane ではなく **task ごと**。orchestrator は `task_spec` の 1 行目付近に
`段: A | B | C | 調査` を書く。書き忘れは **B 扱い**（着手時の初期目安）。軸は「壊れたときに戻せるか、誰を巻き込むか」。

| 段 | 目安 | Ready 前の自己レビュー | PR | merge |
|---|---|---|---|---|
| A: 直し | 1 か所の修正 / doc / 設定値。revert 1 発で戻る | なし（gate と claims で足りる） | 出す | lead |
| B: 機能 | 複数ファイル / 新しい挙動 / UI | moody-blues（COMMIT READY まで収束 loop）。履歴を PR 本文に | 出す | lead |
| C: 危ないもの | daemon lifecycle / guard / protocol・wire の形 / plugin release / 実機 / 2 repo にまたがる / 大規模変更 | santa（moody-blues × sticky-fingers、異種モデル交差推奨） | **draft** → lead レビュー後 ready | lead レビュー後 **user が可否** |
| 調査 | 読む・実測する・設計案。何も変えない | — | 出さない（`spike/` or `exp/`、報告は wire） | — |

着手時の段は初期目安であり、出荷（Ready / PR）時は実物の diff を `vp flow classify --format json`（または `flow_progress`）で分類した段を使う（分類結果に基づく段の上下どちらも事前承認不要。ただし分類取得失敗を A 扱いせず、原因を解消してから出荷する）。

**PR / GitHub Issue 本文のメタデータ記載位置（最下部フッター）**: `Memory:` と `Tier:` は冒頭ではなく、本文（`## 概要` 〜 `## 検証結果` など）の**最下部に `---` 区切りのフッター**として置く（プレビューや通知の先頭を概要にするため）:

```markdown
（本文：## 概要 〜 ## 検証結果 など）

---
Memory: mem_xxxxxxxx
Tier: C (vp flow classify: 大規模な実装変更 (9 impl files, 4736 lines))
```

全段共通: TDD・gate・Ready は証拠付き。禁止 = daemon 再起動 / swap / merge / 他 lane の worktree。
**repo をまたぐ契約**（コマンド名・wire の形・API・mise の task 名）は相手側の**実物**で突き合わせてから Ready。
正本は VP repo の `AGENTS.md`「sub lane の権限 — task の段」。

---

## handoff 標準 pattern

### A. 推奨: `flow_handoff`（1 call）

```
mcp__vantage-point__flow_handoff
  name: "<slug>"
  task_spec: "<markdown 仕様>"
  mode: "auto" | "hitl"      # default: hitl
  agent: "claude"            # claude(default) / codex / grok / opencode / shell
  model: "opus"              # 機械的=sonnet / 中核設計=opus
  # branch 省略時 wip/<slug>（branch-step）。slug は [a-z0-9-]+、大文字と _ は拒否
  base: "origin/nightly"     # 未 push の local branch も可
  nudge: true                # false = 完全 async（CLI flag は --no-nudge）
```

CLI: `vp flow handoff <slug> --task-spec <file|->`

→ lane 作成 + `wire_send` + nudge を atomic 実行。失敗時は lane を削除して rollback。

### B. 低レベル fallback（3 step）

```
# 1. lane 作成（agent 付きで立てる場合は MCP `add_sub` を使う）
mcp__vantage-point__add_sub  name: "<slug>"   # branch 省略時 wip/<slug>、base は origin/nightly
  → worktree 作成 + agent spawn
  → zero-config で .mcp.json / CLAUDE.local.md / .env を auto-symlink
  （注意: CLI `vp lane new <slug>` は engine を自動起動しない軽量 worktree）

# 2. task spec を wire で送信
mcp__vantage-point__wire_send
  to: ["agent@<repo>/<slug>"]
  body: {
    kind: "task",
    category: "command",      # default（wire_ack まで再掲示）
    title: "...",
    task_spec: "<markdown 仕様>",
    mode: "auto" | "hitl",
    priority: "high",
    scope_outs: ["..."]
  }

# 3. nudge（MCP には無い、CLI のみ）
vp lane nudge <repo>/<slug> \
  "task が届いています。mcp__vantage-point__wire_recv で確認して着手。"
```

### C. 並列追跡

```
mcp__vantage-point__flow_progress    → flow_state / control_surrender / sub_status / unread_wire_count
mcp__vantage-point__wire_inbox       → 未読数だけ軽量確認（cursor 不触り）
mcp__vantage-point__wire_recv        → question / 完了報告の本文取得
mcp__vantage-point__wire_ack         → command msg を処理した後に ack
```

**進捗の可視化は board 1 枚を `update`** するのが定石:

```
mcp__vantage-point__read_board                        → 進捗 item の id を取る
mcp__vantage-point__update  id: "<id>", content: ...  → 積み増さず書き換える
```

### D. HITL reply

```
mcp__vantage-point__wire_send
  to: ["agent@<repo>/<slug>"]
  reply_to: "<相手の msg id>"
  body: { kind: "approve" | "modify" | "clarify", category: "command", ... }
  → control 再 surrender（自走に戻る）
```

---

## 他プラグインとの連携（各正本スキルへの入口）

他プラグインの細則はここに複写せず、該当プラグインの正本スキルを参照します。

| plugin / skill | dev flow での役割 |
|---|---|
| `chronista-style` / `codeflow` | P1-P6 全体の開発フロー（Spark → Conception → GO → … → Learning） |
| `chronista-style` / `council` | P2（4 voice 合議） |
| `chronista-style` / `spec-design-guide` | P3・P6（What / How の Living Doc。`Draft \| Active` のみ、アーカイブは `git rm`） |
| `chronista-style` / `parallel-dev` | P4（隔離・出荷の 2 層モデルと 2B worktree 配置規約） |
| `chronista-style` / `branch-step` | P4-P6（`git next` / `restack` / `sweep` / `board`） |
| `team-bucciarati` / `moody-blues`・`santa-method` | P6（段 B の収束レビュー / 段 C の独立 2 reviewer 敵対的検証） |
| `creo-memories` | P1-P6（Why・アクション・スレッド・`propose` の正本） |

---

## 落とし穴

| 症状 | 原因 / 対処 |
|---|---|
| lane address が解決しない | 1 分節の bare `<repo>` を渡している。`<repo>/lane/<name>`（2 分節 `<repo>/<name>` も可） |
| `add_sub` が `invalid sub name` で落ちる | name は `[a-z0-9-]+`。大文字 / `_` は丸めずに拒否される（design 73） |
| `stand` param が弾かれる | `agent` に改名（値 `echoes` → `claude`） |
| command msg が何度も nudge される | 受信側が `wire_ack` を忘れている（**受信 ≠ ack**） |
| `flow_progress` が古い値を返す | read-only cache。最新は `wire_recv` 側で確認 |
| board が進捗ログで溢れる | `show` で積み増している。`read_board` → `update` に切り替える |
| engine を途中で替えたい | **できない**（engine は不変属性）。隣に新しい lane を立てる |
| 手放したのに進まない | `flow_state` が `stuck`（dirty あり + commit なし）か確認 → 介入候補 |

---

## 真の paradigm shift

### 「dev = orchestrated stream of memories」

従来は spec が markdown / 議論が Slack / trail が git log に分散。新しくは idea → 議論 → spec → 実装 → review → learn が**全部 memory で trail** され、全 lane が同じ memory graph に access し、AI agent が一級市民として参加します。

### 「lane × wire × memory = AI cognition OS」

- **lane** = isolation（各作業台が独立した process / git context）
- **wire** = communication（inter-lane message + state machine event）
- **memory** = persistence（decision trail + knowledge）

3 つ揃って「人 + AI が pair で開発する environment」が物理的に成立します。

### 「control surrender は orchestration の単位」

lane が対等になったことで、orchestration の実体は「**どの lane から control を手放し、どこで握り直すか**」の判断連鎖だけになりました。6 state FSM が wire pattern からそれを derive し、orchestrator は lane 群の control 状態を一望して、必要な lane にだけ介入します。

これは「**複数 lane を同時並走させながら、orchestrator 側の認知コストを一定に保つ**」構造で、並列開発の規模拡張を可能にします。

---

## 関連 references

- canonical memory: `mem_1CbUUzvguCptQPU4eWTKHx`（dev-flow overview）
- knowledge layer: `mem_1CbUPuphWcEQq39MGX8k7z`（creo × KDL Ruby × Projection Engine 構想）
- VP 命名エピック台帳: `mem_1CdQxvayZBB3E768g1mDbQ`
- VP design doc: doc 44（lane の対等化 / D4 / P2）、doc 54（働き手モデル・起草）、doc 28（delegation）
- vantage-point skill: `skills/vantage-point/SKILL.md` — tool surface と語彙の SSOT
- 関連プラグイン（正本）: `chronista-style`（`codeflow` / `spec-design-guide` / `parallel-dev` / `branch-step` / `council`）/ `team-bucciarati`（`moody-blues` / `santa-method`）/ `creo-memories`
