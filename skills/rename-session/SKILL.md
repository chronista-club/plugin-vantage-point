---
name: rename-session
description: LM Studio のローカルモデルから日本語セッション名を生成して提示する。
metadata:
  version: "0.29.2"
---

# 日本語セッション名

VP 管理下の Lead / Sub-lane では VP 本体の **歩荷くん（`vp-bokka` / 国産 PLaMo 常駐推論、`session-naming` role・`vp lane rename --auto`）** による自動日本語命名が標準。本 skill は、VP 非管理の単独セッションや Bokka 未稼働環境でローカル LM Studio から手動でタイトル候補を作る軽量補助として使う。

会話の主題を日本語1〜2文に要約する。ローカルの LM Studio (`http://localhost:1234`) が利用できる場合に `/v1/models` のモデルで `/v1/chat/completions` を呼び、15字以内・体言止めのタイトルを生成する。JSON は Python 等の encoder で作り、要約をシェルコードへ直接埋め込まない。接続・応答エラーを確認し、未起動ならその旨を伝える。ユーザーが別の方法を選ぶまではクラウドへ送らない。

生成したタイトルを提示する。ホストにセッション名変更機能があればその正規の操作を案内する（Claude Code は `/rename <タイトル>`）。機能がなければ候補の提示まで。アプリ内部のセッションファイルは編集しない。
