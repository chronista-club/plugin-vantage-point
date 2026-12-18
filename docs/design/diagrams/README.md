# Design Diagrams

`plugin-vantage-point` の構成図（`.drawio` 編集用正本 + 閲覧用 SVG）。作成・保守は `chronista-style` の `diagram` スキルに従う。

## 図の一覧と視点

| 図 | 原本（`.drawio`） | 閲覧用 SVG | ページ・視点 |
|---|---|---|---|
| ① システム全体像 & 配布境界図 | [01-architecture-boundary.drawio](01-architecture-boundary.drawio) | [01-architecture-boundary.svg](01-architecture-boundary.svg) | `01 Architecture & Distribution` — AI Host / plugin / `vp` CLI (brew) / `vp-daemon` / `vp-app` (GPUI) / `lnx-server` の配布境界と接続経路 |
| ④ コントローラ棲み分け & `Inspect` Rack 構成図 | [04-controller-inspect-rack.drawio](04-controller-inspect-rack.drawio) | [04-controller-inspect-rack.svg](04-controller-inspect-rack.svg) | `04 Controllers & Inspect Rack` — `ROTO` / `LPD8`（R-Peek `Inspect` 専用・One-Tap Live Sync）と `nanoKONTROL2`（L-Rail `Devices`・Lane 専用）の排他 Lease 分離 |

## 図と地の割り当て・凡例

- **図（前面カード）**: 主要プロセス・プラグイン・物理コントローラ・主要パネル。強調したい主経路と Inspect 専用経路に accent 色を使用。
- **地（背景領域）**: 配布単位・実行環境（`AI HOST & PLUGIN` / `VANTAGE POINT 本体` / `MIDI / GEAR 基盤` / `R-PEEK · Inspect` / `L-RAIL · Devices`）。
- **裏（下段メモ欄）**: 配布境界の前提、hooks の単一入口、One-Tap Live Sync の詳細、裏（`⚙` 設定パネル）と配置の正本。
- **線種と矢印**: 実線 = 稼働中。矢印は接続・呼出・物理入力 / Lease 接続を始める向きを表す。未確認事項（Grok CLI の実機確認待ち）は文字で明記している。

## 事実・計画・未確認の別（照合日: 2026-12-18）

- **確認した事実**:
  - `vantage-point` `nightly` `a7ac800a` / `vp 0.110.0`（`vp --help`、MCP 31 tools、`crates/vp-app/src/ui/{lrail,rrail,devices_panel,lane_rack,rrail_inspector,workspace}.rs`、`docs/design/{95,96,97,98,99,100,102}`）
  - `creo-ui` `9ad2d42f`（`docs/design/05-creo-inspector.md`、One-Tap Live Sync・InspectRack 最上部 ROOT 固定）
  - `plugin-vantage-point` 現行 manifest / hooks / skills / tests
- **計画**: 該当なし（両図とも稼働中構成のみを描画）。
- **未確認**: Grok CLI の Claude 互換動作・`modules` の扱い（実機確認待ち）。

## 生成環境・フォント・アイコン

- **Creo UI revision**: `2e5c085`（`tokens/color/themes/sora-light.json` および Phosphor アイコン埋め込み。ライセンスは同ディレクトリの [PHOSPHOR-LICENSE](PHOSPHOR-LICENSE) を参照）
- **書体**: 本文 `Gen Interface JP, system-ui, sans-serif`、等幅 `UDEV Gothic 35NFLG, ui-monospace, monospace`（未導入端末ではシステムフォントへフォールバック）

## SVG を書き出し直すコマンド

`.drawio` を draw.io デスクトップアプリで編集したあと、以下のコマンドで閲覧用 SVG（編集データ埋め込み・最適化・明暗追従）を再生成する:

```bash
drawio --export --format svg --embed-diagram --optimize-svg --border 32 --page-index 1 \
  --output docs/design/diagrams/01-architecture-boundary.svg \
  docs/design/diagrams/01-architecture-boundary.drawio

drawio --export --format svg --embed-diagram --optimize-svg --border 32 --page-index 1 \
  --output docs/design/diagrams/04-controller-inspect-rack.svg \
  docs/design/diagrams/04-controller-inspect-rack.drawio
```
