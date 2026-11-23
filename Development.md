[[Home]] > [[Development]]

# 開発ガイド

ビルド工程はなく、HTML と素の JavaScript（`<script>` で読み込むグローバル関数）だけで出来ています。

## 取得とローカル実行

サブモジュールを含めて clone します。

```
git clone --recursive git@github.com:yoya/image.js.git
# clone 済みなら
git submodule update --init
```

Web Worker や `fetch` を使うため `file://` では動かないページがあります。HTTP サーバ経由で開いてください。

```
cd image.js
python3 -m http.server 8765
# http://localhost:8765/
```

## ディレクトリ構成

| パス | 内容 |
|---|---|
| `*.html` / `*.js` | デモページ。`foo.html` の処理は同名の `foo.js` |
| `worker/*.js` | Web Worker 側の処理（`worker/foo.js` は `foo.html` 用） |
| `lib/*.js` | 共通ライブラリ。[[Library]] 参照 |
| `index.html` / `index.js` | トップページ（機能一覧と検索） |
| `index.css` / `soft.css` | 共通スタイル。`soft.css` は `index.css` の後に読み込むテーマ |
| `img/` | サンプル画像 |
| `icc/` | ICC プロファイル（`rgb/`: sRGB, AdobeRGB, DisplayP3, ROMM-RGB, BT.2100 PQ など / `cmyk/`: JapanColor, FOGRA, SWOP など） |
| `data/` | CIE 等色関数のデータ（CIE 1931 2°, 1964 10°, Judd-Vos 補正, Stiles & Burch 10° 個人別）。CSV を `csv2json*.php` で JSON 化 |
| `dist/` | 外部ライブラリ（下表） |
| `tests/` | lib/statistics.js を Node で試すスクリプト（現状 `Statistics.max_min` が無く途中で止まる） |

### 外部ライブラリ（dist/）

| パス | 用途 | 使うページ |
|---|---|---|
| `dist/yoya/lcms.js` (submodule) | Little-CMS の JS/WASM 版。[lcms.js wiki](https://github.com/yoya/lcms.js/wiki) | lcms |
| `dist/imaya/zlib.js` (submodule) | zlib の inflate / deflate | icc, pngfilter |
| `dist/imageprocessing-labs` (submodule) | FFT | spectrum |
| `dist/nokiatech/heif.gh-pages` (submodule) | HEIF デコーダ | （実験中） |
| `dist/jscolor/` | カラーピッカー | dotize, colortransfer, twittericon |

## ページの作り方

`copy.html` / `copy.js`（画像をそのままコピーするだけのページ）が雛形です。

### HTML

```html
<head>
  <title> Foo </title>
  <link rel="stylesheet" href="index.css">
  <link rel="stylesheet" href="soft.css">
  <script src="lib/page.js"></script>   <!-- 共通ヘッダ -->
</head>
<body>
  <label class="param"><span class="name">maxWidthHeight</span>
    <input data-bind="maxWidthHeight" type="range" min="16" max="2048" step="1" value="640">
    <input data-bind="maxWidthHeight" type="text" size="5"></label>
  <canvas id="srcCanvas" class="borderRed"></canvas>
  <canvas id="dstCanvas" class="borderBlue"></canvas>
  <script src="lib/drop.js"></script>
  <script src="lib/bind.js"></script>
  <script src="lib/canvas.js"></script>
  <script src="foo.js"></script>
</body>
```

- `lib/page.js` は `<title>` を見出しにした共通ヘッダ（トップへのリンク、ファイル選択ボタン、ドロップの案内）を差し込みます。
- 入力は赤枠（`borderRed`）、出力は青枠（`borderBlue`）が慣例です。

### JavaScript

```js
"use strict";
document.addEventListener("DOMContentLoaded", function() {
    const srcCanvas = document.getElementById("srcCanvas");
    const dstCanvas = document.getElementById("dstCanvas");
    const srcImage = new Image();
    const params = {};
    srcImage.onload = function() { draw(); };
    dropFunction(document, function(dataURL) {   // ドロップ・貼り付け・ファイル選択
        srcImage.src = dataURL;
    }, "DataURL");
    bindParams(params, function(key, elem, rel) { // パラメータ変更
        draw();
    }, { keys: ["maxWidthHeight"] });
    function draw() {
        drawSrcImage(srcImage, srcCanvas, params.maxWidthHeight);
        // srcCanvas の ImageData を getRGBA / setRGBA で処理して dstCanvas へ
    }
});
```

### パラメータのバインド（lib/bind.js）

`data-bind="キー"` を付けた要素を `bindParams(params, callback, {keys})` で `params[キー]` に結び付けます。

- 同じキーの要素同士（range とテキスト欄など）は自動で同期します。
- 値の型は text 以外の要素で決まります（range/number → 数値、checkbox → 真偽値、select multiple → 配列、他は文字列）。
- callback は `(key, elem, rel)`。`rel` はスライダーを離したなど確定時に `true`、ドラッグ中は `false`。
- 確定した値は URL クエリ（`?key=value`）に書き出され、ページを開くときに読み戻されます。旧形式の `?要素id=value` も読めます。
- JS 側から `params` を書き換えたときは `syncParamsToElements(params)` で画面に反映します。

### Web Worker（lib/worker.js）

重い処理は `worker/foo.js` に分け、`workerProcess` 経由で呼びます。

```js
const worker = new workerProcess("worker/foo.js");
worker.process(srcCanvas, dstCanvas, { gamma: params.gamma }, rel);
```

```js
// worker/foo.js
importScripts("../lib/canvas.js");
onmessage = function(e) {
    const srcImageData = e.data.image;  // srcCanvas の ImageData
    const dstImageData = new ImageData(srcImageData.width, srcImageData.height);
    // ... e.data.gamma を使って処理 ...
    postMessage({ image: dstImageData }, [dstImageData.data.buffer]);
};
```

- 結果は `dstCanvas` に自動で描画されます。srcCanvas / dstCanvas は配列でも渡せます（複数入出力）。
- 処理中に来た要求は最新の 1 件だけ保持し、終わり次第実行します。第 4 引数 `sync` が真なら実行中の処理を打ち切ってすぐ始めます。
- Worker 内で例外が出ると Worker を作り直し、画面に「処理中にエラーが発生しました」と通知します。
- 処理中アイコン（lib/loading.js）は `process` が自動で出し入れします。
- 処理後に結果を使いたいときは `worker.addListener(function(dstImageData, data) {...})`。

### トップページへの追加

`index.html` の該当カテゴリの `<ul>` に追加します。

```html
<li><a href="foo.html"><span class="en">Foo</span><span class="ja">ふー</span></a></li>
```

`.en` / `.ja` の文字列が検索対象です。見出しの件数（`<span class="count">`）も更新してください。
