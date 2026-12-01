# 中学地理 ラボ（第1〜4章）

「徹底演習テキスト 中学地理」第1〜4章の要点に、Step3（チャレンジ問題）を解くための考え方を、要点の流れの中に入れた学習アプリです（加筆の印はつけず、すべて要点として、関係する項目の近くに並べています）。4つの章を1つにまとめています。

- 第1章 世界と日本のすがた／第2章 世界のさまざまな地域／第3章 地域調査と日本の地域的特色／第4章 日本の諸地域
- 各章：動かせるラボ（地球儀・地図・雨温図・地形図の立体表示・カードなど）＋要点のタップ確認＋Step3道場（類題）＋時事
- 保護者：全章の記録の確認と、スプレッドシート貼り付け用の成績コピー

## 進め方（1周目・2周目）

ホームのいちばん上で切りかえます。スマホで使うことを前提にしています。

- **1周目：要点→問題（7日間）**：1日2〜3節。各節は「要点の赤い空らんをめくる → すぐ下の問題を解く」だけ。実験とギミックは「💡ヒント」を押したときだけ出ます
  - 1日目 第1章①②③／2日目 第1章④⑤⑥／3日目 第2章①②／4日目 第2章③④／5日目 第3章①②③／6日目 第3章④・第4章①／7日目 第4章②③④
- **2周目：まちがいをギミックでじっくり**：1周目でまちがえた問題がある節だけが並びます。実験・予想・なぜ？をつなぐ・仕分け・白地図で確かめてから、同じ問題を解き直します。正解すると一覧から消えます
- 問題は、各章のStep3道場の類題108問を節ごとに分けたものです（記録の区分は今までどおり「Step3道場」）
- スマホでは、記述はキーボード入力が先に出ます（「✏️手で書く」で手書きに切りかえ）。白地図と漢字は指で書けます

## 要点の図解（さわらなくてよい・くり返し再生）

要点が文字だけの羅列にならないよう、135の要点に図解を139点つけています。操作は不要で、画面に入ると自動でくり返し動きます。

- 地図（87点）：場所の点・なぞる線（山脈・川・海流・航路）・風の矢印・国のぬり分け
- 都道府県のぬり分け（7点）、棒グラフ・帯グラフ（13点）、流れ図（16点）、雨温図（1点）
- 手がきの動く図（12種・15点）：季節風と雪、領海と排他的経済水域、地軸と季節、自転、対蹠点、時差、等高線、扇状地と三角州、人口ピラミッド、ドーナツ化と都心回帰、加工貿易、促成・抑制栽培
- 数値はワークの要点にあるものと、一般的な統計のおよその値です。地図は位置をつかむための略図です

## 要点の中のギミック（歴史アプリと同じ考え方）

要点は読むだけにせず、上から進むと自然にStep3の記述まで届くようにしています。

- 🎯 **まず予想してから読む**：先に予想を選ぶと、その下の要点が開きます（20か所）
- 📷 **写真**：赤い空らんを全部めくると、その場所や物の写真が出ます（Wikipediaの記事の代表画像を通信で取得。つながらないときは出ません）
- 🔗 **なぜ？をつなぐ**：理由を順にならべて因果をつなぎ、そのまま一文にして手で書けます（35か所）
- 🗂 **仕分け**：カードを分類します（34か所）

## ✏️ Apple Pencilで書くところ（要点の中に配置）

独立したコーナーは作らず、関係する要点のすぐ下に入れています。

- 🗺 **白地図にかく**（22か所）：赤道・本初子午線・東経135度・季節風・海流・造山帯・太平洋ベルトなどを、その要点の下で白地図にかきます。「答え合わせ」でずれを測って正しい線を重ねます
- 🔗 **なぜ？を一文で書く**：つないだ流れを隠して手で書き、模範とくらべます
- ✏️ **漢字を書く**（104語）：各ラボの要点の最後で、その節の漢字をマスに書き、答えとくらべて○×をつけます
- 📝 **記述**（28問）：Step3道場の記述は手書きで答えます

Pencilで書き始めると、指はスクロール用になります（「指でも書く」で切りかえ）。指だけでも書けます。
記録は「予想／なぜ／仕分け／白地図／手書き記述／手書き（なぜ）／漢字」の区分でスプレッドシートにも追記されます（列は今までと同じ）。

## 公開方法（GitHub Pages）
index.html・icon.png・.nojekyll・README.md をリポジトリ直下に置き、Settings → Pages で公開します。1ファイル完結で通信なしでも動きます（写真だけは通信が必要です）。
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
// 「美咲 地理 学習記録」用 Apps Script（記録の追記 ＋ 端末間の同期）
function doPost(e) {
  const d = JSON.parse(e.postData.contents);
  const ss = SpreadsheetApp.getActiveSpreadsheet();
  if (d.rows && d.rows.length) {
    const sh = ss.getSheetByName('記録') || ss.insertSheet('記録');
    if (sh.getLastRow() === 0) sh.appendRow(d.head);
    sh.getRange(sh.getLastRow() + 1, 1, d.rows.length, d.rows[0].length).setValues(d.rows);
  }
  if (d.reset || d.state) {
    const lock = LockService.getScriptLock();
    lock.waitLock(20000);
    try {
      const cur = readState_(ss);
      if (d.reset) { if ((d.ep || 0) > (cur.ep || 0)) writeState_(ss, { ep: d.ep }); }
      else if ((d.state.ep || 0) > (cur.ep || 0)) writeState_(ss, merge_({ ep: d.state.ep }, d.state));
      else if ((d.state.ep || 0) === (cur.ep || 0)) writeState_(ss, merge_(cur, d.state));
    } finally { lock.releaseLock(); }
  }
  return ContentService.createTextOutput('ok');
}
function doGet(e) {
  const out = JSON.stringify(readState_(SpreadsheetApp.getActiveSpreadsheet()));
  const cb = e && e.parameter && e.parameter.callback;
  if (cb && /^[A-Za-z0-9_]+$/.test(cb)) return ContentService.createTextOutput(cb + '(' + out + ')').setMimeType(ContentService.MimeType.JAVASCRIPT);
  return ContentService.createTextOutput(out).setMimeType(ContentService.MimeType.JSON);
}
function syncSheet_(ss) { return ss.getSheetByName('同期') || ss.insertSheet('同期'); }
function readState_(ss) {
  const sh = syncSheet_(ss), n = sh.getLastRow();
  if (!n) return {};
  try { return JSON.parse(sh.getRange(1, 1, n, 1).getValues().map(function (r) { return r[0]; }).join('')); } catch (err) { return {}; }
}
function writeState_(ss, o) {
  const sh = syncSheet_(ss), s = JSON.stringify(o), rows = [];
  for (let i = 0; i < s.length; i += 40000) rows.push([s.slice(i, i + 40000)]);
  sh.clearContents();
  sh.getRange(1, 1, rows.length, 1).setNumberFormat('@').setValues(rows);
}
function merge_(a, b) {
  ['reveal', 'gm'].forEach(function (k) { a[k] = a[k] || {}; for (const x in (b[k] || {})) a[k][x] = 1; });
  ['quiz', 'gx'].forEach(function (k) {
    a[k] = a[k] || {};
    for (const x in (b[k] || {})) {
      const p = a[k][x], q = b[k][x];
      if (!p) { a[k][x] = q; continue; }
      const more = (q.ok + q.ng) > (p.ok + p.ng);
      p.ok = Math.max(p.ok, q.ok); p.ng = Math.max(p.ng, q.ng);
      if (more && 'last' in q) p.last = q.last;
    }
  });
  const seen = {}; a.dojo = a.dojo || [];
  a.dojo.forEach(function (x) { seen[x.id + '|' + x.t] = 1; });
  (b.dojo || []).forEach(function (x) { if (!seen[x.id + '|' + x.t]) { seen[x.id + '|' + x.t] = 1; a.dojo.push(x); } });
  a.dojo.sort(function (x, y) { return x.t - y.t; });
  if (a.dojo.length > 600) a.dojo = a.dojo.slice(-600);
  return a;
}
```

### 端末をまたいだ同期（iPhoneとiPad）

上のコードは、記録の追記に加えて、進み具合を「同期」シートに保存します（中身は機械用の文字列なので、さわらないでください）。

- アプリを開いたとき（と、1分以上はなれてもどったとき）に、ほかの端末の進み具合を取りこみます
- 答えると、数秒後にその端末の分を送ります。通信できないときは、次につながったときに送ります
- 要点の空らん・予想・ギミックの✓・道場の記録は足し合わせます。正解・不正解の回数は、両方の端末で通信なしに進めたときだけ少なく数えることがあります（正確な回数は「記録」シート）
- 保護者画面の「記録をリセット」は、ほかの端末にも次に開いたときに伝わります
- 記録先のURLはアプリ本体に書きこんであるので、どの端末も開くだけでつながります（端末ごとの設定は不要）。URLを替えたときは、index.html の `GAS_DEFAULT` を書きかえます

以前のコードから入れかえたときは、**デプロイ → デプロイを管理 → 編集（鉛筆）→ バージョン「新バージョン」→ デプロイ** で更新します（URLは変わりません）。

「章別まとめ」「復習リスト」「日ごと」のシートは「記録」から自動で集計されます。URLを知っている人は誰でも記録を書きこめるので、URLは公開しないでください。通信できないときの記録は端末にためて、次につながったときに送ります。
