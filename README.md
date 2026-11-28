# 中学地理 ラボ（第1〜4章）

「徹底演習テキスト 中学地理」第1〜4章の要点に、Step3（チャレンジ問題）を解くための考え方を「＋加筆」として足した学習アプリです。4つの章を1つにまとめています。

- 第1章 世界と日本のすがた／第2章 世界のさまざまな地域／第3章 地域調査と日本の地域的特色／第4章 日本の諸地域
- 各章：動かせるラボ（地球儀・地図・雨温図・地形図の立体表示・カードなど）＋要点のタップ確認＋Step3道場（類題）＋時事
- 保護者：全章の記録の確認と、スプレッドシート貼り付け用の成績コピー

## 公開方法（GitHub Pages）
index.html・icon.png・.nojekyll・README.md をリポジトリ直下に置き、Settings → Pages で公開します。1ファイル完結で通信なしでも動きます。
章ごとのアプリを同じサイトで使っていた場合、その記録は初回に引きつがれます。

## データ
世界地図：Natural Earth（world-atlas）／日本地図：@svg-maps/japan／描画：d3-geo。雨温図や統計は学習用のおよその値です。

## Googleスプレッドシートへの自動記録

記録用シート「美咲 地理 学習記録」（シート名「記録」）に、1問ごとに1行ずつ追記します。

1. スプレッドシートを開く → 拡張機能 → Apps Script
2. 下のコードを貼り付けて保存
3. デプロイ → 新しいデプロイ → 種類「ウェブアプリ」、実行ユーザー「自分」、アクセス「全員」
4. 表示されたURL（…/exec）を、学習する端末で一度だけ次の形で開く（以後はその端末に設定が残ります）
   `https://(アプリのアドレス)/?gas=(表示されたURL)`
   アプリの「保護者」画面の入力欄に貼り付けても同じです

```js
function doPost(e) {
  const d = JSON.parse(e.postData.contents);
  const ss = SpreadsheetApp.getActiveSpreadsheet();
  const sh = ss.getSheetByName('記録') || ss.insertSheet('記録');
  if (sh.getLastRow() === 0) sh.appendRow(d.head);
  if (d.rows.length) sh.getRange(sh.getLastRow() + 1, 1, d.rows.length, d.rows[0].length).setValues(d.rows);
  return ContentService.createTextOutput('ok');
}
```

「章別まとめ」「復習リスト」「日ごと」のシートは「記録」から自動で集計されます。URLを知っている人は誰でも記録を書きこめるので、URLは公開しないでください。通信できないときの記録は端末にためて、次につながったときに送ります。
