[[Home]] > [[Library]]

# 共通ライブラリ（lib/）

いずれも `<script src="lib/xxx.js">` で読み込むグローバル関数・クラスです（モジュール化はしていません）。Worker からは `importScripts("../lib/xxx.js")` で使います。依存関係は自動解決されないので、必要なものを順に読み込んでください。

## ページ基盤

| ファイル | 内容 | 主な関数 |
|---|---|---|
| [page.js](https://github.com/yoya/image.js/blob/master/lib/page.js) | 共通ヘッダ、画面下の通知 | `pageNotify(message)` |
| [drop.js](https://github.com/yoya/image.js/blob/master/lib/drop.js) | ファイルのドロップ・貼り付け・選択ボタン | `dropFunction(target, func, "DataURL" \| "ArrayBuffer")` |
| [bind.js](https://github.com/yoya/image.js/blob/master/lib/bind.js) | `data-bind` によるパラメータのバインドと URL クエリ同期、表・カーソル・キー入力 | `bindParams`, `syncParamsToElements`, `bindTableFunction`, `bindCursolFunction`, `bindkeyFunction` |
| [worker.js](https://github.com/yoya/image.js/blob/master/lib/worker.js) | Web Worker の呼び出しと結果の描画 | `new workerProcess(file)`, `.process()`, `.addListener()` |
| [loading.js](https://github.com/yoya/image.js/blob/master/lib/loading.js) | 処理中アイコン（300ms 以上かかるときだけ表示） | `loadingStart`, `loadingEnd` |

使い方は [[Development]] を参照。

## 画素・canvas

| ファイル | 内容 | 主な関数 |
|---|---|---|
| [canvas.js](https://github.com/yoya/image.js/blob/master/lib/canvas.js) | 画素の読み書き、描画、リサイズ、ヒストグラム、パレット | `getRGBA`, `setRGBA`, `drawSrcImage`, `drawSrcImageData`, `copyCanvas`, `rescaleCanvas`, `cropImageData`, `getColorHistogram`, `drawHistgramGraph`, `transformImageDataToLinearRGB` |
| [canvas_interpolation.js](https://github.com/yoya/image.js/blob/master/lib/canvas_interpolation.js) | 画素補間 | `getRGBA_NN`（最近傍）, `getRGBA_BL`（バイリニア） |
| [interpolate.js](https://github.com/yoya/image.js/blob/master/lib/interpolate.js) | 補間カーネル | `cubicBC`, `lanczos`, `lanczosFast` |
| [image.js](https://github.com/yoya/image.js/blob/master/lib/image.js) | アルファ乗算されていない ImageData の取得（WebGL2 経由。無ければ 2D canvas） | `loadImageData` |
| [convolve.js](https://github.com/yoya/image.js/blob/master/lib/convolve.js) | 分離可能カーネルの畳み込み | `convolveImage` |
| [kernel.js](https://github.com/yoya/image.js/blob/master/lib/kernel.js) | カーネル生成 | `makeKernel_Gaussian`, `makeKernel_PascalTriangle_1D/2D`, `makeKernel_Mean_1D` |
| [smoothing.js](https://github.com/yoya/image.js/blob/master/lib/smoothing.js) | 平滑化 | `convertSmoothing`, `smoothingBilateral` |
| [vignette.js](https://github.com/yoya/image.js/blob/master/lib/vignette.js) | ビネット | `mogrifyVignette` |
| [level.js](https://github.com/yoya/image.js/blob/master/lib/level.js) | レベル補正 | `sigmoid` |
| [moment.js](https://github.com/yoya/image.js/blob/master/lib/moment.js) | 画像モーメント | `getMomentSet`, `getGravityCenter`, `getMomentAngle` |
| [projection.js](https://github.com/yoya/image.js/blob/master/lib/projection.js) | 正距円筒・魚眼の座標変換 | `equirectangular2xyz`, `fisheye2xyz` ほか逆変換 |
| [testcard.js](https://github.com/yoya/image.js/blob/master/lib/testcard.js) | テストカード画像 | `getTestcardImage` |

## 色

| ファイル | 内容 | 主な関数 |
|---|---|---|
| [color.js](https://github.com/yoya/image.js/blob/master/lib/color.js) | 色空間変換 | `sRGB2linearRGB` / `linearRGB2sRGB`, `RGB2XYZ` / `XYZ2RGB`, `xy2XYZ`, `xy2uv`, `RGB2YCbCr`, `RGB2YUV_BT601/709`, `RGB2YIQ`, `RGB2YDbDr`, `RGB2HSV`, `RGB2HSL`, `RGB2CMYK`, `RGB2Xyb`（いずれも逆変換あり） |
| [cie.js](https://github.com/yoya/image.js/blob/master/lib/cie.js) | 等色関数データの読み込み、色度図とスペクトルのグラフ描画 | `loadCIEXYZdata`, `drawDiagramBase`, `drawDiagramPoints`, `drawSpectrumGraph` |

色空間そのものの解説は [[ColorSpace]] にまとめています。

## 数値計算・グラフ

| ファイル | 内容 | 主な関数 |
|---|---|---|
| [math.js](https://github.com/yoya/image.js/blob/master/lib/math.js) | sinc, ガウス, パスカルの三角形, 射影変換係数 | `sinc`, `gaussian`, `homography`, `homographyCoeffByMarkers` |
| [matrix.js](https://github.com/yoya/image.js/blob/master/lib/matrix.js) | 行列 | `invertMatrix`, `interpMatrix` |
| [statistics.js](https://github.com/yoya/image.js/blob/master/lib/statistics.js) | 統計（`Statistics.*`、Node からも require 可） | `average`, `variance`, `variance_covariance`, `normalize` |
| [graph.js](https://github.com/yoya/image.js/blob/master/lib/graph.js) | 折れ線・曲線グラフの描画 | `drawGraph`, `drawCurveGraphLine` |
| [sound.js](https://github.com/yoya/image.js/blob/master/lib/sound.js) | Web Audio で音を鳴らす | `noteOn`, `getScaleTable` |

## ファイル形式

バイナリ解析系のページ（format, jpegmeta, icc, lcms, lzw, pngfilter）で使うパーサです。

| ファイル | 内容 |
|---|---|
| [binary.js](https://github.com/yoya/image.js/blob/master/lib/binary.js) | バイト列の読み書き（`Binary`） |
| [utils.js](https://github.com/yoya/image.js/blob/master/lib/utils.js) | 雑多なユーティリティ（`Utils`） |
| [jpeg.js](https://github.com/yoya/image.js/blob/master/lib/jpeg.js) / [png.js](https://github.com/yoya/image.js/blob/master/lib/png.js) / [gif.js](https://github.com/yoya/image.js/blob/master/lib/gif.js) / [bmp.js](https://github.com/yoya/image.js/blob/master/lib/bmp.js) / [tiff.js](https://github.com/yoya/image.js/blob/master/lib/tiff.js) | 各形式のチャンク・セグメント解析（`IO_JPEG` など。`verifySig` で形式判定） |
| [icc.js](https://github.com/yoya/image.js/blob/master/lib/icc.js) | ICC プロファイル解析（`IO_ICC`） |
| [lzw.js](https://github.com/yoya/image.js/blob/master/lib/lzw.js) | GIF の LZW 展開（`IO_LZW`） |
| [ibviewer.js](https://github.com/yoya/image.js/blob/master/lib/ibviewer.js) | 解析結果のバイナリ表示（`ImageBinaryViewer`） |

`noused.js` は使わなくなった関数の置き場です。
