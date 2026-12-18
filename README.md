# mensa-event

Japan Mensa イベント参加者ページの入口です（GitHub Pages）。

`index.html` は、Google Apps Script で動いている参加者用ウェブアプリ（`/exec`）を画面いっぱいに表示します。
メールの個人リンク（`#t=…`）はウェブアプリにそのまま渡し、住所欄からは消します。

- ウェブアプリの住所を変えるときは、`index.html` の `APP_URL` を書き換えます。
- 本体のコードは Apps Script 側にあります。
