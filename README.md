# MatchBridge｜1件ずつなら通る対応付けを、一緒に追加してよい？

[配布ZIPをダウンロード](./MatchBridge-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


2つの保守部門がサービス分類の対応表を更新します。提案1行目だけでも、2行目だけでも、新しい矛盾はありません。ところが両方を加えると、**A → X → Y → Z → D** がすべて厳密な対応（exactMatch）でつながり、以前から登録されていた「Aに対しDはより広い分類」という対応と矛盾します。

MatchBridgeは、SKOSの現行対応表と追加案をローカルで読み、どの矛盾が以前からあったか、どれが新しいか、**その矛盾を発生させるのに提案の何行が最低限必要か**を照合します。

日本語の確認票（配布ZIP内: `examples/result/review.ja.html`） · A4見本（配布ZIP内: `examples/result.ja.pdf`） · 1行だけの場合（配布ZIP内: `examples/left/review.ja.html`） · English（配布ZIP内: `README.en.md`） · モデルと比較（配布ZIP内: `docs/model.md`） · 検証（配布ZIP内: `docs/verification.md`） · [MIT](LICENSE)

## 試す

ZIPを展開し、このREADMEのフォルダーで実行します。Python 3.12以降推奨。標準ライブラリのみで、通信やアカウントは不要です。

```sh
python3 matchbridge.py examples/base.nt examples/proposal.nt new-review
```

Windowsでは先頭を `py -3` に変更できます。最後の引数にはまだ存在しないフォルダーを指定してください。

- `review.ja.html`：新規1件、既存1件。新規の根拠に必要なのは**提案の1・2行目**です。3行目のcloseMatchは厳密対応の連鎖を作りません
- `review.json`：対象の関係、根拠となる経路、元の文・行番号、最低追加数を記録します。逆向きにたどった場合も、参照元の文は原文の向きです
- `introduced-witness.nt`：新規の矛盾を再現するために選んだ根拠文だけを集めたRDFです。複数の新規矛盾がある場合は各根拠の和集合です。すべての矛盾を直す最小修正案ではありません
- 2番目の入力を `examples/left-only.nt` または `examples/right-only.nt` にすると、新規はどちらも0件です。既存の1件は残ります

対象は追加のみの提案と、5種類のSKOS対応関係を記した単純なN-Triplesの抜粋です。完全なRDFデータセットや語彙の妥当性は判定しません。関係の変化・削除、別名による概念同一性、独自の推論規則は対象外です。元ファイルを書き換えたり、識別子のサイトにアクセスしたりはしません。見本はすべて架空です。
