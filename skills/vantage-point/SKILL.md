---
name: vantage-point
description: AI ネイティブ開発環境 — board 視覚化、並列 lane 展開、wire inter-agent 通信、dev-flow orchestration、GUI
  live tuning を実現する MCP server。Claude Code 用 dashboard tool
metadata:
  version: "0.29.2"
  tags: dashboard, board, mcp, inter-agent, lane, dev-flow, gui-tuning
---

## ホスト共通の読み方

このディレクトリが共有定義の正本。Claude Code は `.claude-plugin`、Codex は `.codex-plugin` から同じ skills を読む。Grok CLI は Claude 互換形式を対象とするが実機確認待ち。
本文中の `Agent`、`Bash`、`Read` や MCP の名前は Claude 表記の例。利用中のホストで提供された同等のツールを発見して使う。存在しないツール・モデル・実行結果を仮定しない。`${CLAUDE_PLUGIN_ROOT}` の資料パスは、この skill から辿れるプラグインルートに読み替える。

# Vantage Point

> **AI ネイティブ開発環境** — Claude Code セッション中に board 視覚化、並列 lane 展開、wire inter-agent 通信、dev-flow orchestration、GUI live tuning を実現する MCP server。

VP は「ブラウザビューア」ではなく、開発体験そのものを構成する **6 つの柱**を提供します:

1. **board 🧭** — markdown / HTML / URL / ログ / draw.io を貼る台。item は id を持ち、`update` で書き換えられる（`vp-app` は GPUI ネイティブ GUI 中心、Board のみ遅延子 WebView）
2. **lane** — 作業台（cwd / branch / board / layout を持つ checkout）。lead + subs の並列開発環境
3. **wire** — repo 跨ぎ inter-agent 通信（永続 thread + delivery policy）
4. **dev-flow** — `flow_handoff` / `flow_progress` で並列 orchestration
5. **GUI live tuning** — `editor_*` / `layout_*` で AI が GUI を直接調律（HITL ループ）
6. **screenshot** — `capture_window` / `vp shot` で UI 状態を PNG 化、Read tool で AI が視認

---

## 語彙（v0.56 命名エピックで確定）

JoJo 由来の愛称は **VP v0.56（PR #936〜#946）で全廃**され、機能名へ移行しました。SSOT = VP 本体 `CLAUDE.md`「アーキテクチャ命名体系」。

```
daemon ⚙️  (Process Manager / 常駐デーモン)
  ├── repo 📦  (Repo Runtime / 各機能が同居する場)
  │     ├── conversation 💬  (AI との会話層 — host / 翻訳 / transcript)
  │     ├── board 🧭  (Information Navigator / 貼る台)
  │     └── runner 🌿  (Code Runner)
  ├── devices 🧲  (machine scope / device registry)
  └── device_io 🌫️  (lane scope / device I/O)

軸: agent（claude / codex / grok / opencode / agy / muse / vpcode / shell）× mode（tui / gui）
GUI 容器 = Pane（app 専用語）。部品 = component / 常駐 = service。総称「Stand」は廃止。
```

**旧名で書かれた doc / memory を読むときの対応表**:

| 旧 | 現行 |
|---|---|
| Paisley Park / PP / Canvas | **board** |
| Gold Experience / GE | **runner** |
| Star Platinum / SP / project（容器の義） | **repo** |
| TheWorld / World | **daemon** |
| Echoes | **conversation** |
| Stand / stand | **agent**（engine 軸）/ component / service に分解 |
| The Hand | **shell**（agent の一種） |
| `@world` | **`@machine`** |
| act（chat / tui） | **mode**（gui / tui） |

### address

| 種別 | 形 | 例 |
|---|---|---|
| **lane address** | `<repo>/lane/<name>`（lead は `<repo>/lane/lead`） | `vantage-point/lane/lead` / `vantage-point/lane/feat-api` |
| **wire address** | `agent@<repo>` / `agent@<repo>/<name>` | `agent@vantage-point/feat-api` |
| **board inbox** | `board@<repo>/<name>` | `board@vantage-point/feat-api` |

> ⚠️ lane address の正規形は **`<repo>/lane/<name>`**（#1000）。2 分節 `<repo>/<name>` と旧形 (`<repo>/sub/<name>` / `<repo>/conductor` / `<repo>/performer/<name>`) は parse 側が受理して正規化しますが、**新しく書く記述は正規形で**。
>
> **`lead` は役割ではなく予約名**です。`LaneKind`（Conductor / Performer）は撤去され、「lane は役割状態を持たない」(doc 44 D4) になりました。lane は全て対等で、lead lane は *たまたま開発起点である* lane にすぎません。orchestrate するかどうかは運用の話であって、lane の属性ではない。

> **予約名は `lead`**（VP v0.83、#1191）。旧世代 `conductor` → `root` → `main` は legacy として受理され `lead` に正規化されます。`lead` が 1 つ決まれば他は **sub**（対の語は sub のまま。follow / worker 等は立てない）。
>
> **一括置換してはいけない 3 つ**: `list_lanes` の `kind` 引数は今も `'root' | 'sub'`（`kind: "lead"` はエラーにならず空配列が返る）。`flow_progress` の lead lane は top-level の **`root` キー**に入る。lane の代表 session は今も **「root session」**（`sessions.root`）。これらは lane の予約名ではなく本体側の契約・語なのでそのまま。

---

## クイックスタート

```bash
vp app start     # vp-app GUI を起動（daemon が無ければ auto-launch）
```

repo runtime は vp-app sidebar から expand → auto-spawn。起動していなくても、MCP ツールを呼べば自動的に起動します。

---

## 典型シナリオ

### 1. board に貼る

```
mcp__vantage-point__show
  content: "# 進捗\n- A 完了\n- B 着手"
  content_type: "markdown"
  title: "進捗"
```

### 2. 貼ったものを書き換える（積み増さない）

```
mcp__vantage-point__read_board      → item の id を取る
mcp__vantage-point__update
  id: "<その id>"
  content: "# 進捗\n- A 完了\n- B 完了"
```

進捗表・テスト結果・設計の現行形は **1 枚を update** する。board が「流れるログ」ではなく「現在の状態を映す面」になります。

### 3. Chains / 横断整理 / 非起動観測

```bash
vp chain init && vp chain run check        # 定番 Chains の初期化・隔離実行（reborn_exit = 75）
vp tidy                                    # 登録 repo 横断の整理整頓（--apply で回収）
vp observe list                            # 別 session を起こさずに保存記録を観測
```

### 4. 並列 lane 展開 + handoff

```
# 推奨: atomic handoff
mcp__vantage-point__flow_handoff
  name: "feat-api"
  task_spec: "<markdown 仕様>"
  mode: "auto" | "hitl"      # default: hitl
  agent: "claude"            # claude(default) / codex / grok / opencode / shell
  model: "opus"              # 機械的作業=sonnet / 中核設計=opus

# 低レベル fallback
mcp__vantage-point__add_sub  name: "feat-api"   # branch 省略時 wip/feat-api
mcp__vantage-point__wire_send      to: ["agent@<repo>/feat-api"], body: { kind: "task", category: "command", task_spec: "..." }
# nudge は CLI で（MCP に lane_nudge は無い）:
#   vp lane nudge <repo>/feat-api "task が届いています。wire_recv で確認して着手。"
```

`flow_progress` で全 lane の git status + 未読 wire + `flow_state` / `control_surrender` を 1 view で監視。

### 5. repo 跨ぎ inter-agent 通信

```
mcp__vantage-point__wire_send    to: ["agent@creo-memories"], body: { text: "review request", category: "command" }
mcp__vantage-point__wire_inbox   # 未読数だけ（cursor 不触り）
mcp__vantage-point__wire_recv    timeout: 10
mcp__vantage-point__wire_ack     message_id: "<id>"   # 処理"後"に
mcp__vantage-point__wire_thread  message_id: "<id>"   # 系譜を辿る
```

thread は `prev` parent-pointer で表現されます（`thread_id` は無い）。

### 6. GUI を AI が調律する（HITL ループ）

```
mcp__vantage-point__editor_fields                              # 弄れる knob を知る
mcp__vantage-point__editor_set   id: "sb.text.base", value: 1.75   # 画面が即変わる
mcp__vantage-point__editor_values                              # ユーザーの手調整も含めて回収
# → AI が自分の Edit で source に落とす（書き戻し tool は無い。これが正規経路 = doc 48 D-B）
```

```
mcp__vantage-point__layout_get   scope: "app"
mcp__vantage-point__layout_set   scope: "app", notation: "console | board/runner", attention: { runner: 0 }
mcp__vantage-point__layout_history  scope: "app"   # 人間が組んだ形 / AI の変更を監査
```

### 7. 画面を見て確かめる

```bash
vp shot -o /tmp/vp.png --region main       # CLI が上位互換（--region / --rect / --series）
```
```
mcp__vantage-point__capture_window  path: "/tmp/vp.png"
```

→ Read tool で PNG を視覚 review。

---

## MCP Tools 一覧（VP `v0.110` 基準、全 31 個）

### board 🧭

| Tool | 用途 |
|------|------|
| `show` | 現 lane の board に item を貼る（`markdown` / `html` / `log` / `url` / `drawio`） |
| `update` | board item を **id 指定で in-place 置換**（位置と title は保持） |
| `read_board` | board の全 item を id / title / content_type / 全文つきで取得（newest-first） |
| `clear` | board を clear |
| `capture_window` | vp-app window 全体を PNG capture |
| `switch_lane` | active lane 切替（`lead` or sub 名） |

### lane

| Tool | 用途 |
|------|------|
| `add_sub` | Sub lane を作成（worktree + agent spawn）。`agent` / `base` / `model` 指定可（注: CLI `vp lane new` は engine 非起動の軽量 worktree） |
| `delete_sub` | Sub lane を片付け（`cleanup: false` で dir 残置） |
| `list_lanes` | 全 lane 一覧（`address` / `branch` / `sessions` / `sub_status` / `mailbox_addresses` / `repo_addresses` 付き）。filter 引数 `kind` = `root`（= lead） \| `sub` |
| `lane_url` | lane に残る永続ローカルリンク集（`set` / `list` / `rm` / `probe`。CLI・sidebar と同じ store） |

> lane への text 注入と console 読み取りは **CLI のみ**: `vp lane nudge <lane> <text>` / `vp lane capture <lane>`

### dev-flow

| Tool | 用途 |
|------|------|
| `flow_handoff` | lane 作成 + `wire_send` + nudge を atomic（失敗時 rollback） |
| `flow_progress` | 全 lane の git status + 未読 wire + `flow_state`（6 state）/ `control_surrender` / 実物 diff 段を集約 |

### wire

| Tool | 用途 |
|------|------|
| `wire_send` | wire address に送信。`reply_to` なし = 新規 thread root（送信境界で `kind`/`category` 正規化） |
| `wire_recv` | 未読受信（読むと cursor 前進） |
| `wire_inbox` | 未読数だけ確認（cursor 不触り） |
| `wire_ack` | `category: command` の受領確認（**処理後**に打つ） |
| `wire_thread` | message 系譜 trace（root-first、cursor 不触り） |

### delegation（async future）

| Tool | 用途 |
|------|------|
| `delegate` | task を doer lane に委譲し turn を park（spin-wait 不要） |
| `complete` | 委譲 task の outcome 報告（`done` / `failed` / `needs_input`） |
| `respond` | doer の `needs_input` への回答 |

### Chains & Observation

| Tool | 用途 |
|------|------|
| `chain` | 明示 `.luau` Chain の操作（`action`: `list` / `init` / `check` / `run` / `status` / `logs` / `resume` / `cancel` / `clear` / `begin` / `step` / `reborn` / `finish` / `fail`） |
| `observation_list` | 保存済み session の記録能力を列挙（対象を起動しない） |
| `observation_inspect` | 対象の保存記録から現在地と固定 snapshot を読む |
| `observation_read` | 固定 snapshot から古い記録へ遡る |

### GUI live tuning

| Tool | 用途 |
|------|------|
| `editor_fields` | live-tunable な design knob 一覧（id / label / type / cssVar / constraints） |
| `editor_values` | 現在値を読む（**ユーザーの手調整も含む**） |
| `editor_set` | knob を設定（即座に画面反映、永続化はしない） |
| `layout_get` | pane layout（notation / attention / shares / locks）を読む |
| `layout_set` | pane layout を設定（即適用 + settle-log に author `ai` で記録） |
| `layout_history` | settle-log（`human` / `ai` / `scene` の変更履歴） |

### process

| Tool | 用途 |
|------|------|
| `restart` | repo runtime restart（引数なし、session 状態保持） |

**詳細な param は `reference/mcp-tools.md`**。

---

## MCP ↔ CLI pair invariant

VP は「同じ logic を MCP（AI 用）と CLI（人間用）の両方から expose する」を invariant として持ちます。**現在 2 方向に例外があります** — これを知っていると「どちらで叩くか」の判断が速くなります。

### MCP のみ（CLI pair なし）

`read_board` / `update` / `editor_fields` / `editor_values` / `editor_set` / `layout_get` / `layout_set` / `layout_history`

→ いずれも対象が **GUI の生きた状態**（board item の id、画面上の CSS var、pane の attention field）。CLI の一発実行モデルでは掴めないため。

### CLI のみ（MCP pair なし）

| CLI | 用途 |
|---|---|
| `vp lane nudge` / `vp lane capture` | lane への text 注入 / console 読み取り |
| `vp lane new`（軽量 worktree）/ `fork` / `status` / `cleanup` / `history` / `origin` / `rename` | engine 非起動の worktree 作成・派生・棚卸し・自動/手動命名（`--auto`） |
| `vp lane slots` / `slot-new` / `slot-close` | console slot の増減（**1 lane に session を複数座らせる**、doc 46 P5） |
| `vp pane delete <item_id>` | board item の個別削除 |
| `vp flow classify` | 実物 diff から出荷時の段（A / B / C）を分類（daemon 不要） |
| `vp tidy` | 登録 repo 横断の整理整頓（既定 dry-run、`--apply` で回収） |
| `vp bokka init\|check\|sync\|status\|serve\|role` | 常駐ローカル推論（国産 PLaMo 最優先）とモデル荷揚げ・役割切替 |
| `vp wire watch` / `watch-supervised` / `discover` / `hook-check` / `deleg-thread` | 購読・federation discovery・hook・委譲観測 |
| `vp now` | session の「今なにを」を 1 行報告（**サブタスクの切れ目ごとに打つ想定**） |
| `vp events` | event log（agent の episodic memory） |
| `vp repos` / `vp sync` / `vp auth` / `vp midi` | repo 管理・ghost repo 除去・Creo ID 認証・MIDI 操作 |

### `list_lanes` vs `vp ps` vs `vp lane ls`

- **`list_lanes`** — 現 repo の全 lane。`sub_status` / `mailbox_addresses` 付き
- **`vp ps`** — daemon 配下の全 repo runtime 一覧
- **`vp lane ls`** — fs scan の簡易表示（runtime 不要）
- **`vp lane ls --detail`** — `list_lanes` の CLI pair（runtime 稼働中のみ）

---

## アーキテクチャ

```
daemon ⚙️ — 常駐、全 repo runtime を統括
  │
  └── repo 📦 (Repo Runtime) — repo 単位の容器
        ├── conversation 💬 — AI との会話層（host / 翻訳 / transcript）
        │                     mode: tui（PTY console）/ gui（ChatView + HITL 4 面）
        ├── board 🧭 — 貼る台（item は id を持つ）
        ├── runner 🌿 — Code Runner（process 管理）
        └── lane — 作業台（cwd / branch / board / layout を持つ checkout）
              ├── lead      — 開発起点 lane（予約名。役割ではない。旧 root / main）
              └── <name>    — 並列 lane（worktree）
                    └── slot × 0..N — 1 lane に session が複数座れる（doc 46 P5）
                          agent: claude / codex / grok / opencode / shell
                          root session = lane の代表
```

lane は全て対等です（doc 44 D4）。「orchestrate する側 / される側」は **運用上の役割**であって、lane が持つ状態ではありません。

### 1 lane = 1 session ではない

**lane には session（slot）が 0..N 枚座ります**（doc 46 P5 / A5-2 で実装済み）。`pty_slots`（tui の端末）/ `term_attaches`（Term grid）/ `chat_engines`（gui）はいずれも `(lane, session)` 粒度で保持されます。

かつて「端末を持てるのは root session だけ」という制約がありましたが、これは lane の性質ではなく **slot の枚数**が作っていた制約で、既に解消されています。

**root session が特別なのは「lane の代表」である点だけ** — mailbox（wire の読み手）/ pid / Dead 判定 / 省略時の解決先を担います。

```bash
vp lane slots <lane>       # この lane の console slot 一覧
vp lane slot-new <lane>    # console をもう 1 枚立てる
vp lane slot-close <lane>  # 1 枚閉じる
```

> slot 操作は **CLI のみ**（MCP tool は無い）。`list_lanes` の各 lane には `sessions`（`focused` / `root` / `sessions[]`）と `slots` が入るので、session 一覧は MCP でも読めます。
>
> VP は更に「**働き手（worker）**」という identity 層（VP 発行 id の永久欠番 / 代表の自動継承と空位許容）へ向かっています（doc 54）。**モデルの物理（複数 session）は上記のとおり実装済み**で、未実装なのは identity 層 — 現状の session 鍵は `SessionKey`（lane 内の小整数、Reset で再利用）です。

---

## board の表示モデル

- `show` した内容は現 lane の board に **item として積まれる**。各 item は **id** を持つ
- **`update` で id 指定の in-place 置換ができる** — 未知 id は意図的に loud fail（黙って重複を作らない）
- `pane_id` は撤去済み。現行は `scope` のみで値は `lane` 一択
- `append` は MCP に無く CLI (`vp pane show --append`) のみ
- lane を切り替えると board も切り替わる（`switch_lane`）

### content_type

| タイプ | 説明 |
|--------|------|
| `markdown` | **デフォルト** — レポート・表・文書（純 GPUI 描画） |
| `html` | **UI-First Blueprint / インタラクティブ視覚モック**（`--color-*` テーマ変数自動注入済み + `<style>` + `<script>` + inline SVG を積極的に使ってよい） |
| `log` | ログ形式（追記向け） |
| `url` | 外部 URL を iframe 埋め込み |
| `drawio` | draw.io `<mxfile>` 図版（ページ切替・ズーム・`source_path` 保存追従） |

### markdown の中の URL は `<…>` で囲む

日本語の文で URL を素のまま書くと、全角の「）」「、」と後ろの文までリンクに巻き込まれる。board (`marked`) も Claude Code の terminal も GFM の自動リンクで、URL の終わりを**半角の空白か `<`** で決めるため (末尾の `)` `.` を外す決まりは半角の記号にしか効かない)。日本語は空白で区切らないので、次の半角空白までが全部 URL になり、途中の `` `code` `` も飲み込まれる。

```markdown
❌ demo の web（http://localhost:13571）を建て直し、`/threads` が 200
   → リンクは「http://localhost:13571）を建て直し、`/threads`」(marked 18 で実測)
✅ demo の web（<http://localhost:13571>）を建て直し、`/threads` が 200
```

- board に貼る時も、mako への返答でも、URL は `<…>` で囲む。表の中など囲めない所は、URL の直後に半角の空白を置く
- リンクにしない (見せるだけ) なら `` `http://…` ``

---

## wire delivery policy

`wire_send` の `body.category` で delivery を制御します:

| category | 挙動 |
|----------|------|
| `command` | **default**。受信者が `wire_ack` するまで再 nudge |
| `event` / `data` / `state` / `log` | fire-and-forget、再掲示なし |

- **store が真実、push は加速**: message は lane 単位の store に届く（配送不能な状態は存在しない）。送信境界で `kind`/`category` 正規化・アクション要求 8 種の `command` 自動昇格を行い、Chat 送信時にも root session へ未読合流する（2 層ネイティブ配送、VP `design 93`）
- **ack は処理後に**: `wire_recv` で受信しただけでは ack にならない。未 ack の `command` は再掲示され続ける。`needs_user` は**ユーザー本人の回答を relay してから `wire_ack`** する
- 未 ack の手紙は後任に引き継がれます（受領即 ack が「後任に二重配送させない礼儀」）

---

## トラブルシューティング

| 症状 | 対処 |
|------|------|
| repo runtime が stale（sidebar 緑だが console 壊れ） | vp-app sidebar の 🔄（Restart）ボタン |
| lane が dead 化 | lifecycle monitor が 5s 以内に検知 → sidebar 赤 dot → 手動 respawn |
| `mcp_call timeout` | `restart` / `vp restart-all` |
| `wire_*` が動かない | runtime 起動確認（`vp app start` → sidebar expand）、wire address を再確認（`agent@<repo>` / `agent@<repo>/<name>`） |
| command msg が何度も nudge される | 受信側が `wire_ack` を忘れている |
| lane address が「見つからない」 | 1 分節の bare `<repo>` は parse されない。`<repo>/lane/<name>`（または `<repo>/<name>`）で指定 |
| `stand` パラメータが弾かれる | `agent` に改名済み（値 `echoes` → `claude`） |
| `read_pane` / `list_canvas` / `capture_canvas` が無い | `read_board` / `capture_window` に統合・改名済み |
| `editor_*` / `layout_*` が失敗する | **vp-app 稼働が前提**（`vp app start`） |
| `update` が id エラーで落ちる | 仕様（未知 id は loud fail）。`read_board` で id を取り直す |

---

## リポジトリ整理整頓と `.vp/` の責務境界（1A / 2B）

- **1A（`.vp/` 純化と揮発物の repo 外退避）**: `<repo>/.vp/` に置くのは **`lanes/`・`sub-files.kdl`・`chains/`・`tasks/` のみ**（repo 共通設定は `.vp.kdl`）。ビルドログ・スクショ・計測 JSON・一時メモなどの揮発物は repo 内や `.vp/` 直下へ置かず、XDG state 領域（`~/.local/state/vp/scratch/<repo>/`、daemon ログは `~/.local/state/vp/log/`）へ逃がす
- **2B（worktree 物理箱の統一）**: `~/repos/` 直下には repo 本体だけを置く。VP 管理下の repo では、小タスクの軽量 worktree（`vp lane new`、engine 非起動）も並列 sub lane も `<repo>/.vp/lanes/<slug>` に一本化し、`vp lane cleanup` / `vp tidy --apply` / `git sweep --apply` で畳む
- **他プラグインとの境界（描くだけ・二重実装しない）**: ブランチ運用・Living Doc 規約・単一 repo の衛生診断の正本は `chronista-style`（`git board` / `git sweep --json` / `repo-hygiene --json`）。VP は `.vp/`・lane の物理回収と複数 repo 横断の可視化（`vp tidy`）に徹し、規約を二重実装しない

---

## 開発・dogfooding tip（maintainer 向け）

- GUI 変更の実機確認は `mise run app:swap`（DRY build → `/Applications/VantagePoint.app` 差し替え → 起動）
- log は XDG state zone: `~/.local/state/vp/log/`
- daemon 再起動は 2 種: `vp daemon stop` = gentle（repo runtime 温存）/ cascade（全停止）。lane 内から検証するときは gentle 側
- サブタスクの切れ目で `vp now` を打つと、session の「今なにを」が 1 行で board / sidebar に残る

---

## 関連

- **dev-flow skill**: `skills/dev-flow/SKILL.md` — 並列 orchestration の 6 phase
- **詳細リファレンス**: `reference/mcp-tools.md` — 31 tool の完全な param
- **VP GUI 構成の要点**: `vp-app` は GPUI + `creo-ui-gpui`（Board のみ遅延子 WebView）。L-Peek `Lanes` 4 層（1×8 ピン / `ATLASES` Multi-Atlas / `PROCs` / `PAUSED`）、R-Peek（`Inspect` / `Chains` 等、フォーカス優先レイアウト）、L-Rail `Devices`（`nanoKONTROL2` = Lane 専用、`ROTO`/`LPD8` = `Inspect` 専用）、Center 右上ショートカット（`Board ⇧⌘B` / `Terminal ⇧⌘T` / `Lane Summary ⇧⌘O`）。詳細は `docs/design/01-vp-contract-and-distribution.md`
- **VP リポジトリ**: https://github.com/chronista-club/vantage-point
- 関連 memory: mental model（`mem_1CaVnfJRgWtuRgZD9yQSoV`）/ dev-flow overview（`mem_1CbUUzvguCptQPU4eWTKHx`）/ 命名エピック台帳（`mem_1CdQxvayZBB3E768g1mDbQ`）
