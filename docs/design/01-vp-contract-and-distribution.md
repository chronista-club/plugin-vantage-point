# 01. VP 本体との契約と配布境界

> **Status**: Active
> **Related**: [spec 01](../spec/01-plugin-scope.md)、[guide 01](../guide/01-quickstart.md)、[guide 03](../guide/03-host-support.md)、VP 本体 [docs/README.md](https://github.com/chronista-club/vantage-point/blob/nightly/docs/README.md)
> **対象**: `.mcp.json`, `hooks/hooks.json`, `hooks/codex-hooks.json`, `hooks/vp-mod.ts`, `hooks/scripts/lane-status.sh`, `skills/`

## Abstract

[spec 01](../spec/01-plugin-scope.md) の責務境界を実現するため、`plugin-vantage-point` が Vantage Point 本体（基準: `vantage-point` `nightly` `a7ac800a` / `vp 0.110.0`）と取り交わす **通信契約・配布境界・GUI 構成前提・セッション命名の役割分担** を定義する。

## Architecture & 配布境界

プラグインと VP 本体は配布レイヤーが完全に分離している。

| 層 | 配布元 | 含まれるもの |
|---|---|---|
| プラグイン層 | GitHub / `chronista-plugins` カタログ | `.mcp.json`、manifest、`hooks/`、`skills/`、`commands/` |
| VP 本体層 | Homebrew Cask（`chronista-club/tap/vantage-point`） | `vp` CLI（兼 stdio MCP サーバ）、`vp-daemon`、`VantagePoint.app`（`vp-app`） |
| MIDI / Gear 層 | 別プロセス（`lnx-server`） | 物理 MIDI ポートの所有・排他 Lease 調停・仮想ポート `Lnx/*` 発行 |

- **単一入口の原則**: プラグイン側の MCP 宣言は `.mcp.json` の `vp mcp`、command hooks は `vp wire hook-check` / `vp lane ls`、Claude Mods（`hooks/vp-mod.ts`）も `$.process.run(["vp", ...])` と MCP `show`/`update` のみを使う。VP daemon の制御面は Unison（QUIC、既定 `:32000` / `VP_PROFILE=dev` は `:32100`）であり、プラグインは daemon へ独自 HTTP / 内部プロトコルで直結しない。
- **`vp` 不在時の挙動**: `vp` が PATH に無い環境では MCP 接続時にホスト側で接続エラーとなる一方、`SessionStart` hooks は `command -v vp` チェックにより fail-open（無音終了）する。

![① システム全体像 & 配布境界図](diagrams/01-architecture-boundary.svg)

編集用正本: [01-architecture-boundary.drawio](diagrams/01-architecture-boundary.drawio)（凡例・再書き出し手順は [diagrams/README.md](diagrams/README.md)）

## VP 本体側の前提アーキテクチャ（`a7ac800a` 時点の要約）

細則は VP 本体リポジトリの設計書を正本とし、プラグインの skills / hooks が前提とする要点だけを記す。

### 1. GUI アーキテクチャ（`vp-app`）

- **GPUI ネイティブ GUI 中心へ移行**（VP `design 95`）: `vp-app` は公式 `gpui 0.3.0` + `creo-ui-gpui` の純 Rust GPU ネイティブ GUI で構成される。PTY コンソールは `alacritty_terminal` ベースの組み込みネイティブ端末。**Board ペインのみ**、Markdown / Text を純 GPUI で描画しつつ、`html` / `svg` / `mermaid` / `drawio` のときだけ `wry::WebViewBuilder::build_as_child` による遅延子 WebView をマウントする。
- **L-Peek `Lanes` 4 層構造**（VP `design 97`）:
  1. **1×8 ピンストリップ + 1 行フォーカス帯**: `#1〜#8`（`⌘1–8`、nanoKONTROL2 の 8 トラックと 1:1）。
  2. **`ATLASES` 昇格層**: Creo Atlas 単位で兄弟 repo を位置固定表示。**Multi-Atlas 所属（先頭 = Primary）**に対応し、見出しホバーの `↑/↓` でグループ順（`vp-app.kdl` の `atlas-order`）を並び替え可能。見出し右端にインライン `Actions` ドロワーを持つ。
  3. **`PROCs`**: 未昇格の稼働 repo。選択中 repo は定位置で Selected カード（3 段ツリー）へ展開。
  4. **`PAUSED`**: 未昇格の停止中 repo（下端引き出し）。
- **R-Peek のフォーカス優先レイアウト + 共通ヘッダ**（VP `design 95` / `rrail.rs`）:
  - タブは `Prs` / `Code` / `Skills` / `Subagents` / **`Chains`** / `Logs` / **`Inspector`**（`RrailTab`）。
  - 2 つ以上開いているときはフォーカス中の Pane を優先拡大（`Fill`）し、他を上限高さ付き（`NaturalCapped` max 220px）で並べる。最上部に 28px の共通ヘッダ（出しっぱなしアイコン・巡回 `⌥⌘[` / `⌥⌘]`・Solo 切替・幅ピン）を常設。
- **Center 右上ヘッダのショートカット**（`workspace::HeaderShortcut`）:
  - **Board**: `⇧⌘B`（Win / Linux: `Ctrl+Shift+B`）
  - **Open in Terminal**: `⇧⌘T`（`Ctrl+Shift+T`）
  - **Lane Summary**（旧 Observe、メガフォンアイコン）: `⇧⌘O`（`Ctrl+Shift+O`）
- **コントローラ棲み分け & `Inspect` / `Devices`**（VP `design 95` / `a7ac800a` + `creo-ui` `9ad2d42f`）:
  - **R-Peek `Inspect`**（`creo-ui-inspector` の `InspectorPane` を埋め込み）: `CreoRack`（`InspectRack`）をスクロール外の最上部 ROOT へ固定し、**`ROTO-CONTROL`（優先 0） / `AKAI LPD8`（優先 1）を Inspect 専用**として管理する。フェイスプレートの `[● Live]`（One-Tap Live Sync）ON で自動 Lease & Rack 展開（他アプリ占有時は強奪せず `[引き継ぐ]` を表示）、OFF で即時 Lease 解放 & 1U 折畳み。`⚙` で LNX / VP Hub / Deck（KDL × Luau）設定を開く。
  - **L-Rail `Devices`**（User Tools、`devices_panel.rs` + `lane_rack.rs`）: **`nanoKONTROL2` を Lane 専用**とし、`CreoRack` 縦 1U の `LaneRack` で `#1..#8` ピン・`S` / `R` / `LANE ◀▶` / `SESSION ◀▶` / `SET` / `CYC` を双方向投影する。`ROTO` / `LPD8` カードには VP Lease トグルを置かず `Inspect 専用` バッジと「Inspect を開く」（旧設定で VP 占有中なら「VP から解放して Inspect へ渡す」）のみを置く。

![④ コントローラ棲み分け & Inspect Rack 構成図](diagrams/04-controller-inspect-rack.svg)

編集用正本: [04-controller-inspect-rack.drawio](diagrams/04-controller-inspect-rack.drawio)（凡例・再書き出し手順は [diagrams/README.md](diagrams/README.md)）

### 2. CLI / MCP 契約の要点

- **MCP ツール総数**: `vp 0.110.0`（`a7ac800a`）時点で **31 個**（Board 6 / Lane 4 / dev-flow 2 / wire 5 / Delegation 3 / GUI live tuning 6 / Chains 1 / Observation 3 / Process 1）。詳細は [`skills/vantage-point/reference/mcp-tools.md`](../../skills/vantage-point/reference/mcp-tools.md)。
- **軽量 worktree vs engine 付き lane**（VP `design 96 §4`）: `vp lane new` / `vp lane fork` および素の `git worktree add .vp/lanes/<slug>` は **engine を自動起動しない軽量 worktree** を作る。engine を伴う lane 作成は GUI `+`・`vp flow handoff`・MCP `flow_handoff` / `add_sub` を使う。
- **`.vp/` の純化**（VP `design 96 §3`）: `<repo>/.vp/` に置いてよいのは `lanes/`・`sub-files.kdl`・`chains/`・`tasks/` のみ。repo 共通設定は repo root の `.vp.kdl`、揮発物（スクショ・ログ・下書き）は `~/.local/state/vp/scratch/<repo>/` へ置く。
- **Chains**（VP `design 98`）: `vp chain init` で定番 Chains（`check` / `test` / `ship:gate` / `sync` / `tidy`）を書き出し、`vp chain run` や MCP `chain` tool で隔離実行する。承認待ち・周回一時停止は `reborn_exit`（定番 `tidy` では `75`）で `Reborn` 状態に入り、`vp chain resume` で再開する。
- **wire 2 層ネイティブ配送**（VP `design 93`）: 第 1 層で送信境界の `kind` / `category` 取り違え救済・完了同義語（`completion` / `done` / `ready` → `complete`）・アクション要求 `kind` 8 種の `command` 自動昇格を行い、第 2 層で Chat 送信時のインプロセス未読合流（root session のみ、500ms fail-open、UI / Replay で `<system-reminder>` 透過除去）を行う。

### 3. セッション命名の役割分担（Bokka vs `skills/rename-session`）

| 仕組み | 実行場所・モデル | 役割 |
|---|---|---|
| **VP 本体 Bokka**（`vp-bokka` / `Bokka Base`、VP `design 99`） | `vp-daemon` 配下の `bokka-resident`（常駐ローカル推論、国産 **PLaMo** 最優先、既定 `:39281` / 未起動時は `:1234` も探索） | VP 管理下の Lead / Sub-lane（GUI Chat・`flow handoff`・TUI）の自動日本語命名・話題追従更新（`session-naming` / `topic-shift` role、`session:title` Chain、`vp lane rename --auto`）の標準経路 |
| **`skills/rename-session`**（`/vantage-point:rename`） | AI ホストのスキルからローカル LM Studio（`http://localhost:1234`）へ直接問い合わせ | VP 非管理の単独 Claude Code / Codex セッションや Bokka 未稼働環境で、手動で日本語タイトル候補（15 字以内・体言止め）を生成する軽量補助 |

## Hooks / Claude Mods の設計

### 1. ホスト別 hooks 分離

- **Claude Code**（`hooks/hooks.json`）: `SessionStart` の command hooks 2 本に加え、`modules: ["./vp-mod.ts"]` を宣言。
- **Codex**（`hooks/codex-hooks.json`）: Codex の hooks.json パーサが `deny_unknown_fields`（`description` / `hooks` のみ受理）であるため、`modules` を除いたファイルを用意し `.codex-plugin/plugin.json` から参照する。両ファイルの `hooks` 部分は `tests/test_distribution.py` で一致を保証する。
- **Antigravity (`agy`)**: `hooks/scripts/lane-status.sh` が入力 JSON の `hookEventName` / `conversationId` / `workspacePaths` を検出し、Claude / Codex 向けの `hookSpecificOutput` ではなく `injectSteps` 形式でコンテキストを返す。

### 2. `hooks/vp-mod.ts` の実行モデル

- **起動条件**: `CLAUDE_CODE_ENABLE_FUNCTION_HOOKS=1` かつ `VP_REPO` と `VP_LANE` が設定されたセッション。
- **非同期キュー**: 各 hook はキューへ積むだけにとどめ、`session.start` で立てた `$.clock.every(250ms)` の drain ループが dispatch 予算の外で `vp` / `git` を実行する（now-line は最新のみ、diff は 1 回に畳む）。
- **4 機能**:
  1. `vp now` 自動化（手打ち `vp now` 後 120 秒は mod が譲る）
  2. wire nudge 自動 recv / ack（`📨 wire: … message_id=…` を検知し `vp wire recv` → `vp wire ack` を済ませて本文を置換）
  3. diff → board 投影（初回 MCP `show` の `id=` を控えて以後 `update` で 1 枚を差し替え、差分ゼロ時は `✓ 差分なし（clean）`）
  4. daemon guard（lane 内からの daemon 停止系 Bash を deny、`mise run app:swap:detached` と `VP_SWAP_RESTART_DAEMON=1 mise run app:swap:detached` の完全一致のみ許可）

## バージョン・配布境界

- 開発ブランチは `nightly`、安定配布は `main` + `vX.Y.Z` タグ（`chronista-plugins` カタログ経由で配信）。
- バージョン更新・`CHANGELOG.md` のリリース記録・タグ打ちは lead 側で段 C 作業として行い、通常機能・ドキュメント PR では manifest の version を勝手に上げない。
- プラグインのバージョン（`0.29.x`）と VP 本体のバージョン（`0.110.x`）は独立に進行する。互換境界が変わったとき（ツール名・env 名・予約名・hook 契約）に本プラグイン側を追随させる。

## やってはいけない

- **`hooks/codex-hooks.json` に `modules` を混ぜる**: Codex の `/hooks` 読み込み全体が失敗する。
- **`hooks/vp-mod.ts` で closure に `$` を渡す**: `claude plugin validate .` の静的解析が通らない。`$` を受け取る helper はファイル top-level の `function` 宣言に置く。
- **daemon guard の detached 例外に `trim()` や部分一致を使う**: シェル連結（`&&` / `;` / `|` / 改行）や追加引数がすり抜けるため完全一致を維持する。
- **VP 本体や他プラグインの細則を `skills/` に長文複写する**: 本体が進化するたびにドリフトし、常駐コンテキストも圧迫する。正本への参照と本プラグイン固有の契約だけを残す。

## Status log

- 2026-12-18: Living Documentation 整備として初版作成（Active）。VP `nightly` `a7ac800a` / `vp 0.110.0` + `creo-ui` `9ad2d42f` と照合。
