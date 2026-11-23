[[Home]] > [[Tools]]

image.js の全デモページの一覧です。トップページ（[index.html](https://app.awm.jp/image.js/)）と同じ分類で並べています。

- **デモ**: 公開サイト app.awm.jp で開く
- **Worker**: 重い処理を Web Worker（`worker/*.js`）で実行するページ。仕組みは [[Development]] を参照
- **(未実装)**: index.html に項目だけあるもの

## Geometric Transformation（幾何変換）

| デモ | 名前 | Worker | ソース |
|---|---|:-:|---|
| [dotize](https://app.awm.jp/image.js/dotize.html) | Dotty Image ドット化 |  | [html](https://github.com/yoya/image.js/blob/master/dotize.html) / [js](https://github.com/yoya/image.js/blob/master/dotize.js) |
| [areamixing](https://app.awm.jp/image.js/areamixing.html) | Area mixing エリアミキシング |  | [html](https://github.com/yoya/image.js/blob/master/areamixing.html) / [js](https://github.com/yoya/image.js/blob/master/areamixing.js) |
| [mosaic](https://app.awm.jp/image.js/mosaic.html) | Mosaic モザイク | ✓ | [html](https://github.com/yoya/image.js/blob/master/mosaic.html) / [js](https://github.com/yoya/image.js/blob/master/mosaic.js) / [worker](https://github.com/yoya/image.js/blob/master/worker/mosaic.js) |
| [trim](https://app.awm.jp/image.js/trim.html) | Trimming トリミング | ✓ | [html](https://github.com/yoya/image.js/blob/master/trim.html) / [js](https://github.com/yoya/image.js/blob/master/trim.js) / [worker](https://github.com/yoya/image.js/blob/master/worker/trim.js) |
| [transform](https://app.awm.jp/image.js/transform.html) | Transform 回転/移動 | ✓ | [html](https://github.com/yoya/image.js/blob/master/transform.html) / [js](https://github.com/yoya/image.js/blob/master/transform.js) / [worker](https://github.com/yoya/image.js/blob/master/worker/transform.js) |
| [affintrans](https://app.awm.jp/image.js/affintrans.html) | Affin Transform アフィン変換 | ✓ | [html](https://github.com/yoya/image.js/blob/master/affintrans.html) / [js](https://github.com/yoya/image.js/blob/master/affintrans.js) / [worker](https://github.com/yoya/image.js/blob/master/worker/affintrans.js) |
| [helmerttrans](https://app.awm.jp/image.js/helmerttrans.html) | Helmert Transform ヘルマート変換 | ✓ | [html](https://github.com/yoya/image.js/blob/master/helmerttrans.html) / [js](https://github.com/yoya/image.js/blob/master/helmerttrans.js) / [worker](https://github.com/yoya/image.js/blob/master/worker/helmerttrans.js) |
| [gravity](https://app.awm.jp/image.js/gravity.html) | Gravity Layout クロップ/マージン | ✓ | [html](https://github.com/yoya/image.js/blob/master/gravity.html) / [js](https://github.com/yoya/image.js/blob/master/gravity.js) / [worker](https://github.com/yoya/image.js/blob/master/worker/gravity.js) |
| [fisheye](https://app.awm.jp/image.js/fisheye.html) | Fish Eye 魚眼 |  | [html](https://github.com/yoya/image.js/blob/master/fisheye.html) / [js](https://github.com/yoya/image.js/blob/master/fisheye.js) |
| [stride](https://app.awm.jp/image.js/stride.html) | Stride シフト |  | [html](https://github.com/yoya/image.js/blob/master/stride.html) / [js](https://github.com/yoya/image.js/blob/master/stride.js) |
| [rescale](https://app.awm.jp/image.js/rescale.html) | Rescale (TODO: many many..) 拡大縮小 | ✓ | [html](https://github.com/yoya/image.js/blob/master/rescale.html) / [js](https://github.com/yoya/image.js/blob/master/rescale.js) / [worker](https://github.com/yoya/image.js/blob/master/worker/rescale.js) |
| [fcbi](https://app.awm.jp/image.js/fcbi.html) | FCBI 超解像 |  | [html](https://github.com/yoya/image.js/blob/master/fcbi.html) / [js](https://github.com/yoya/image.js/blob/master/fcbi.js) |
| [homography](https://app.awm.jp/image.js/homography.html) | Homography 2 次元射影変換 | ✓ | [html](https://github.com/yoya/image.js/blob/master/homography.html) / [js](https://github.com/yoya/image.js/blob/master/homography.js) / [worker](https://github.com/yoya/image.js/blob/master/worker/homography.js) |
| [flipflop](https://app.awm.jp/image.js/flipflop.html) | Flipflop Mirror 縦横反転 |  | [html](https://github.com/yoya/image.js/blob/master/flipflop.html) / [js](https://github.com/yoya/image.js/blob/master/flipflop.js) |
| [orientation](https://app.awm.jp/image.js/orientation.html) | Orientation オリエンテーション |  | [html](https://github.com/yoya/image.js/blob/master/orientation.html) / [js](https://github.com/yoya/image.js/blob/master/orientation.js) |
| (未実装) | Warp Transform ワープ変換 | | |

## Filter（フィルタ）

| デモ | 名前 | Worker | ソース |
|---|---|:-:|---|
| [rankorder](https://app.awm.jp/image.js/rankorder.html) | RankOrder Filter ランクオーダフィルタ (中央値フィルタ等) | ✓ | [html](https://github.com/yoya/image.js/blob/master/rankorder.html) / [js](https://github.com/yoya/image.js/blob/master/rankorder.js) / [worker](https://github.com/yoya/image.js/blob/master/worker/rankorder.js) |
| [morphology](https://app.awm.jp/image.js/morphology.html) | Morphology モルフォロジー | ✓ | [html](https://github.com/yoya/image.js/blob/master/morphology.html) / [js](https://github.com/yoya/image.js/blob/master/morphology.js) / [worker](https://github.com/yoya/image.js/blob/master/worker/morphology.js) |
| [convolution](https://app.awm.jp/image.js/convolution.html) | Convolution Filter 畳み込み | ✓ | [html](https://github.com/yoya/image.js/blob/master/convolution.html) / [js](https://github.com/yoya/image.js/blob/master/convolution.js) / [worker](https://github.com/yoya/image.js/blob/master/worker/convolution.js) |
| [smoothing](https://app.awm.jp/image.js/smoothing.html) | Smoothing Filter 平滑化(バイラテラル等) | ✓ | [html](https://github.com/yoya/image.js/blob/master/smoothing.html) / [js](https://github.com/yoya/image.js/blob/master/smoothing.js) / [worker](https://github.com/yoya/image.js/blob/master/worker/smoothing.js) |
| [shapenblur](https://app.awm.jp/image.js/shapenblur.html) | Sharpen/Blur 先鋭化/ブラー |  | [html](https://github.com/yoya/image.js/blob/master/shapenblur.html) / [js](https://github.com/yoya/image.js/blob/master/shapenblur.js) |
| [vignette](https://app.awm.jp/image.js/vignette.html) | Vignette ビネット効果 | ✓ | [html](https://github.com/yoya/image.js/blob/master/vignette.html) / [js](https://github.com/yoya/image.js/blob/master/vignette.js) / [worker](https://github.com/yoya/image.js/blob/master/worker/vignette.js) |
| [ordered-dither](https://app.awm.jp/image.js/ordered-dither.html) | Ordered Dither 組織的ディザリング |  | [html](https://github.com/yoya/image.js/blob/master/ordered-dither.html) / [js](https://github.com/yoya/image.js/blob/master/ordered-dither.js) |
| [halftone](https://app.awm.jp/image.js/halftone.html) | Halftoner ハーフトーン |  | [html](https://github.com/yoya/image.js/blob/master/halftone.html) / [js](https://github.com/yoya/image.js/blob/master/halftone.js) |
| [kuwahara](https://app.awm.jp/image.js/kuwahara.html) | Kuwahara 桑原フィルタ | ✓ | [html](https://github.com/yoya/image.js/blob/master/kuwahara.html) / [js](https://github.com/yoya/image.js/blob/master/kuwahara.js) / [worker](https://github.com/yoya/image.js/blob/master/worker/kuwahara.js) |
| [lbp](https://app.awm.jp/image.js/lbp.html) | LBP ローカルバイナリパターン | ✓ | [html](https://github.com/yoya/image.js/blob/master/lbp.html) / [js](https://github.com/yoya/image.js/blob/master/lbp.js) / [worker](https://github.com/yoya/image.js/blob/master/worker/lbp.js) |

## Level Adjustment（レベル調整）

| デモ | 名前 | Worker | ソース |
|---|---|:-:|---|
| [contrast](https://app.awm.jp/image.js/contrast.html) | Contrast コントラスト補正 |  | [html](https://github.com/yoya/image.js/blob/master/contrast.html) / [js](https://github.com/yoya/image.js/blob/master/contrast.js) |
| [gamma](https://app.awm.jp/image.js/gamma.html) | Gamma Correction ガンマ補正 | ✓ | [html](https://github.com/yoya/image.js/blob/master/gamma.html) / [js](https://github.com/yoya/image.js/blob/master/gamma.js) / [worker](https://github.com/yoya/image.js/blob/master/worker/gamma.js) |
| [sigmoid](https://app.awm.jp/image.js/sigmoid.html) | Sigmoid Correction シグモイド補正 | ✓ | [html](https://github.com/yoya/image.js/blob/master/sigmoid.html) / [js](https://github.com/yoya/image.js/blob/master/sigmoid.js) / [worker](https://github.com/yoya/image.js/blob/master/worker/sigmoid.js) |
| [binarize](https://app.awm.jp/image.js/binarize.html) | Binarize 2 値化 | ✓ | [html](https://github.com/yoya/image.js/blob/master/binarize.html) / [js](https://github.com/yoya/image.js/blob/master/binarize.js) / [worker](https://github.com/yoya/image.js/blob/master/worker/binarize.js) |
| [equalize](https://app.awm.jp/image.js/equalize.html) | Equalize ヒストグラム平坦化 |  | [html](https://github.com/yoya/image.js/blob/master/equalize.html) / [js](https://github.com/yoya/image.js/blob/master/equalize.js) |
| [bitdepth](https://app.awm.jp/image.js/bitdepth.html) | Bit Depth ビット深度 | ✓ | [html](https://github.com/yoya/image.js/blob/master/bitdepth.html) / [js](https://github.com/yoya/image.js/blob/master/bitdepth.js) / [worker](https://github.com/yoya/image.js/blob/master/worker/bitdepth.js) |
| [tonecurve](https://app.awm.jp/image.js/tonecurve.html) | Tone Curve |  | [html](https://github.com/yoya/image.js/blob/master/tonecurve.html) / [js](https://github.com/yoya/image.js/blob/master/tonecurve.js) |

## Color Transform（色変換）

| デモ | 名前 | Worker | ソース |
|---|---|:-:|---|
| [saturation](https://app.awm.jp/image.js/saturation.html) | Saturation 彩度 (CSS 定義) |  | [html](https://github.com/yoya/image.js/blob/master/saturation.html) / [js](https://github.com/yoya/image.js/blob/master/saturation.js) |
| [colorcomponent](https://app.awm.jp/image.js/colorcomponent.html) | Color Component 色成分 |  | [html](https://github.com/yoya/image.js/blob/master/colorcomponent.html) / [js](https://github.com/yoya/image.js/blob/master/colorcomponent.js) |
| [alphacomponent](https://app.awm.jp/image.js/alphacomponent.html) | Alpha Component α 成分 |  | [html](https://github.com/yoya/image.js/blob/master/alphacomponent.html) / [js](https://github.com/yoya/image.js/blob/master/alphacomponent.js) |
| [grayscale](https://app.awm.jp/image.js/grayscale.html) | Grayscale グレースケール | ✓ | [html](https://github.com/yoya/image.js/blob/master/grayscale.html) / [js](https://github.com/yoya/image.js/blob/master/grayscale.js) / [worker](https://github.com/yoya/image.js/blob/master/worker/grayscale.js) |
| [colortrans](https://app.awm.jp/image.js/colortrans.html) | Color Transform (add & multi) 色加算/乗算 |  | [html](https://github.com/yoya/image.js/blob/master/colortrans.html) / [js](https://github.com/yoya/image.js/blob/master/colortrans.js) |
| [colormat](https://app.awm.jp/image.js/colormat.html) | Color Transform (matrix) 色変換行列 | ✓ | [html](https://github.com/yoya/image.js/blob/master/colormat.html) / [js](https://github.com/yoya/image.js/blob/master/colormat.js) / [worker](https://github.com/yoya/image.js/blob/master/worker/colormat.js) |
| [colortransfer](https://app.awm.jp/image.js/colortransfer.html) | Color Transformfer 色転送 |  | [html](https://github.com/yoya/image.js/blob/master/colortransfer.html) / [js](https://github.com/yoya/image.js/blob/master/colortransfer.js) |
| [pseudocolor](https://app.awm.jp/image.js/pseudocolor.html) | Pseudo Color 擬似階調 |  | [html](https://github.com/yoya/image.js/blob/master/pseudocolor.html) / [js](https://github.com/yoya/image.js/blob/master/pseudocolor.js) |
| [tint](https://app.awm.jp/image.js/tint.html) | Tint 色合い |  | [html](https://github.com/yoya/image.js/blob/master/tint.html) / [js](https://github.com/yoya/image.js/blob/master/tint.js) |
| [colorreduction](https://app.awm.jp/image.js/colorreduction.html) | Color Reduction 減色 | ✓ | [html](https://github.com/yoya/image.js/blob/master/colorreduction.html) / [js](https://github.com/yoya/image.js/blob/master/colorreduction.js) / [worker](https://github.com/yoya/image.js/blob/master/worker/colorreduction.js) |
| [sepia](https://app.awm.jp/image.js/sepia.html) | Sepia セピア調 |  | [html](https://github.com/yoya/image.js/blob/master/sepia.html) / [js](https://github.com/yoya/image.js/blob/master/sepia.js) |
| [sepia_soramimi](https://app.awm.jp/image.js/sepia_soramimi.html) | Sepia セピア調 (soramimi) |  | [html](https://github.com/yoya/image.js/blob/master/sepia_soramimi.html) / [js](https://github.com/yoya/image.js/blob/master/sepia_soramimi.js) |
| [boostrgyb](https://app.awm.jp/image.js/boostrgyb.html) | R-G Y-B Boost |  | [html](https://github.com/yoya/image.js/blob/master/boostrgyb.html) / [js](https://github.com/yoya/image.js/blob/master/boostrgyb.js) |

## Composite（画像合成）

| デモ | 名前 | Worker | ソース |
|---|---|:-:|---|
| [alphablend](https://app.awm.jp/image.js/alphablend.html) | Alpha Blending アルファ合成 | ✓ | [html](https://github.com/yoya/image.js/blob/master/alphablend.html) / [js](https://github.com/yoya/image.js/blob/master/alphablend.js) / [worker](https://github.com/yoya/image.js/blob/master/worker/alphablend.js) |
| (未実装) | Poisson Composition ポアソン合成 | | |

## Analyze（画像解析）

| デモ | 名前 | Worker | ソース |
|---|---|:-:|---|
| [cie](https://app.awm.jp/image.js/cie.html) | CIE Chromaticity Diagram 色度図 | ✓ | [html](https://github.com/yoya/image.js/blob/master/cie.html) / [js](https://github.com/yoya/image.js/blob/master/cie.js) / [worker](https://github.com/yoya/image.js/blob/master/worker/cie.js) |
| [spectrum](https://app.awm.jp/image.js/spectrum.html) | Spectrum (2D FFT) 2D スペクトル |  | [html](https://github.com/yoya/image.js/blob/master/spectrum.html) / [js](https://github.com/yoya/image.js/blob/master/spectrum.js) |
| [moment](https://app.awm.jp/image.js/moment.html) | Moment モーメント |  | [html](https://github.com/yoya/image.js/blob/master/moment.html) / [js](https://github.com/yoya/image.js/blob/master/moment.js) |
| [diff](https://app.awm.jp/image.js/diff.html) | Diff 差分 |  | [html](https://github.com/yoya/image.js/blob/master/diff.html) / [js](https://github.com/yoya/image.js/blob/master/diff.js) |
| [ssim](https://app.awm.jp/image.js/ssim.html) | SSIM 差分 | ✓ | [html](https://github.com/yoya/image.js/blob/master/ssim.html) / [js](https://github.com/yoya/image.js/blob/master/ssim.js) / [worker](https://github.com/yoya/image.js/blob/master/worker/ssim.js) |
| [huehist](https://app.awm.jp/image.js/huehist.html) | Hue Histogram 色相ヒストグラム |  | [html](https://github.com/yoya/image.js/blob/master/huehist.html) / [js](https://github.com/yoya/image.js/blob/master/huehist.js) |

## Dumper（バイナリ解析）

| デモ | 名前 | Worker | ソース |
|---|---|:-:|---|
| [format](https://app.awm.jp/image.js/format.html) | Format (TODO: WebP) ファイル形式 |  | [html](https://github.com/yoya/image.js/blob/master/format.html) / [js](https://github.com/yoya/image.js/blob/master/format.js) |
| [jpegmeta](https://app.awm.jp/image.js/jpegmeta.html) | JPEG Meta JPEG メタデータ表示 |  | [html](https://github.com/yoya/image.js/blob/master/jpegmeta.html) / [js](https://github.com/yoya/image.js/blob/master/jpegmeta.js) |
| [lzw](https://app.awm.jp/image.js/lzw.html) | LZW デコード |  | [html](https://github.com/yoya/image.js/blob/master/lzw.html) / [js](https://github.com/yoya/image.js/blob/master/lzw.js) |
| [extract](https://app.awm.jp/image.js/extract.html) | Image Extract バイナリから画像抽出 |  | [html](https://github.com/yoya/image.js/blob/master/extract.html) / [js](https://github.com/yoya/image.js/blob/master/extract.js) |
| [icc](https://app.awm.jp/image.js/icc.html) | ICC プロファイル Dump |  | [html](https://github.com/yoya/image.js/blob/master/icc.html) / [js](https://github.com/yoya/image.js/blob/master/icc.js) |
| [lcms](https://app.awm.jp/image.js/lcms.html) | LCMS RGB,CMYK プロファイル変換 |  | [html](https://github.com/yoya/image.js/blob/master/lcms.html) / [js](https://github.com/yoya/image.js/blob/master/lcms.js) |

## Generator（画像生成）

| デモ | 名前 | Worker | ソース |
|---|---|:-:|---|
| [random](https://app.awm.jp/image.js/random.html) | Random 乱数 |  | [html](https://github.com/yoya/image.js/blob/master/random.html) / [js](https://github.com/yoya/image.js/blob/master/random.js) |
| [czp](https://app.awm.jp/image.js/czp.html) | CZP (Circular Zone Plate) |  | [html](https://github.com/yoya/image.js/blob/master/czp.html) / [js](https://github.com/yoya/image.js/blob/master/czp.js) |
| [geoffrey](https://app.awm.jp/image.js/geoffrey.html) | Geoffrey spectrum |  | [html](https://github.com/yoya/image.js/blob/master/geoffrey.html) / [js](https://github.com/yoya/image.js/blob/master/geoffrey.js) |

## Alrorithm（アルゴリズム）

| デモ | 名前 | Worker | ソース |
|---|---|:-:|---|
| [spacefilling](https://app.awm.jp/image.js/spacefilling.html) | Space filling (Hilbert curve) |  | [html](https://github.com/yoya/image.js/blob/master/spacefilling.html) / [js](https://github.com/yoya/image.js/blob/master/spacefilling.js) |
| [k-means](https://app.awm.jp/image.js/k-means.html) | k-Means |  | [html](https://github.com/yoya/image.js/blob/master/k-means.html) / [js](https://github.com/yoya/image.js/blob/master/k-means.js) |
| [goldenangle](https://app.awm.jp/image.js/goldenangle.html) | Golden Angle |  | [html](https://github.com/yoya/image.js/blob/master/goldenangle.html) / [js](https://github.com/yoya/image.js/blob/master/goldenangle.js) |
| [pascal](https://app.awm.jp/image.js/pascal.html) | Pascal's Triangle |  | [html](https://github.com/yoya/image.js/blob/master/pascal.html) / [js](https://github.com/yoya/image.js/blob/master/pascal.js) |
| [fern](https://app.awm.jp/image.js/fern.html) | Barnsley Fern バーンズリーのシダ |  | [html](https://github.com/yoya/image.js/blob/master/fern.html) / [js](https://github.com/yoya/image.js/blob/master/fern.js) |

## Application（応用）

| デモ | 名前 | Worker | ソース |
|---|---|:-:|---|
| [transparent](https://app.awm.jp/image.js/transparent.html) | 透明化 |  | [html](https://github.com/yoya/image.js/blob/master/transparent.html) / [js](https://github.com/yoya/image.js/blob/master/transparent.js) |
| [showa](https://app.awm.jp/image.js/showa.html) | Showa 昭和フィルター | ✓ | [html](https://github.com/yoya/image.js/blob/master/showa.html) / [js](https://github.com/yoya/image.js/blob/master/showa.js) / [worker](https://github.com/yoya/image.js/blob/master/worker/showa.js) |
| [pngfilter](https://app.awm.jp/image.js/pngfilter.html) | PNG filter |  | [html](https://github.com/yoya/image.js/blob/master/pngfilter.html) / [js](https://github.com/yoya/image.js/blob/master/pngfilter.js) |
| [twittericon](https://app.awm.jp/image.js/twittericon.html) | Twitter Icon Maker |  | [html](https://github.com/yoya/image.js/blob/master/twittericon.html) / [js](https://github.com/yoya/image.js/blob/master/twittericon.js) |
| [colorchecker](https://app.awm.jp/image.js/colorchecker.html) | Color Checker |  | [html](https://github.com/yoya/image.js/blob/master/colorchecker.html) / [js](https://github.com/yoya/image.js/blob/master/colorchecker.js) |
| [lb](https://app.awm.jp/image.js/lb.html) | LB ローカル輝度補正 (LBPの改造) | ✓ | [html](https://github.com/yoya/image.js/blob/master/lb.html) / [js](https://github.com/yoya/image.js/blob/master/lb.js) / [worker](https://github.com/yoya/image.js/blob/master/worker/lb.js) |
| [spectrumfilter](https://app.awm.jp/image.js/spectrumfilter.html) | inspired by Spectrum Cube |  | [html](https://github.com/yoya/image.js/blob/master/spectrumfilter.html) / [js](https://github.com/yoya/image.js/blob/master/spectrumfilter.js) |
| [mirror](https://app.awm.jp/image.js/mirror.html) | Mirror 鏡反射 | ✓ | [html](https://github.com/yoya/image.js/blob/master/mirror.html) / [js](https://github.com/yoya/image.js/blob/master/mirror.js) / [worker](https://github.com/yoya/image.js/blob/master/worker/mirror.js) |
| [gravitylens](https://app.awm.jp/image.js/gravitylens.html) | Gravity Lens 重力レンズ |  | [html](https://github.com/yoya/image.js/blob/master/gravitylens.html) / [js](https://github.com/yoya/image.js/blob/master/gravitylens.js) |
| [macroblock](https://app.awm.jp/image.js/macroblock.html) | Macroblock マクロブロック |  | [html](https://github.com/yoya/image.js/blob/master/macroblock.html) / [js](https://github.com/yoya/image.js/blob/master/macroblock.js) |

## Demonstration（デモ）

| デモ | 名前 | Worker | ソース |
|---|---|:-:|---|
| [glitchRGB](https://app.awm.jp/image.js/glitchRGB.html) | Glitch RGB グリッチ RGB |  | [html](https://github.com/yoya/image.js/blob/master/glitchRGB.html) / [js](https://github.com/yoya/image.js/blob/master/glitchRGB.js) |
| [colortimemix](https://app.awm.jp/image.js/colortimemix.html) | Color Mixing over time 継時混色 |  | [html](https://github.com/yoya/image.js/blob/master/colortimemix.html) / [js](https://github.com/yoya/image.js/blob/master/colortimemix.js) |
| [testcard](https://app.awm.jp/image.js/testcard.html) | Testcard |  | [html](https://github.com/yoya/image.js/blob/master/testcard.html) / [js](https://github.com/yoya/image.js/blob/master/testcard.js) |
| [countdown](https://app.awm.jp/image.js/countdown.html) | Count Down |  | [html](https://github.com/yoya/image.js/blob/master/countdown.html) / [js](https://github.com/yoya/image.js/blob/master/countdown.js) |
| [perceptron](https://app.awm.jp/image.js/perceptron.html) | Perceptron パーセプトロン |  | [html](https://github.com/yoya/image.js/blob/master/perceptron.html) / [js](https://github.com/yoya/image.js/blob/master/perceptron.js) |
| [exponential](https://app.awm.jp/image.js/exponential.html) | Exponential 指数関数 |  | [html](https://github.com/yoya/image.js/blob/master/exponential.html) / [js](https://github.com/yoya/image.js/blob/master/exponential.js) |
| [contrastasynchrony](https://app.awm.jp/image.js/contrastasynchrony.html) | Contrasst Asynchrony |  | [html](https://github.com/yoya/image.js/blob/master/contrastasynchrony.html) / [js](https://github.com/yoya/image.js/blob/master/contrastasynchrony.js) |
| [morsecoin](https://app.awm.jp/image.js/morsecoin.html) | Morse Coin モールス信号コイン |  | [html](https://github.com/yoya/image.js/blob/master/morsecoin.html) / [js](https://github.com/yoya/image.js/blob/master/morsecoin.js) |
| [prime6](https://app.awm.jp/image.js/prime6.html) | Prime 6 素数の六方向表示 |  | [html](https://github.com/yoya/image.js/blob/master/prime6.html) / [js](https://github.com/yoya/image.js/blob/master/prime6.js) |

## Etc（その他）

| デモ | 名前 | Worker | ソース |
|---|---|:-:|---|
| [gridchrome](https://app.awm.jp/image.js/gridchrome.html) | Grid Chrome |  | [html](https://github.com/yoya/image.js/blob/master/gridchrome.html) / [js](https://github.com/yoya/image.js/blob/master/gridchrome.js) |
| [cie_ind](https://app.awm.jp/image.js/cie_ind.html) | CIE 10-deg Indivisual Spectrum |  | [html](https://github.com/yoya/image.js/blob/master/cie_ind.html) / [js](https://github.com/yoya/image.js/blob/master/cie_ind.js) |
| [matmulti](https://app.awm.jp/image.js/matmulti.html) | Matrix Multiply 行列の掛け算 |  | [html](https://github.com/yoya/image.js/blob/master/matmulti.html) / [js](https://github.com/yoya/image.js/blob/master/matmulti.js) |
| [2colormixtureillusion](https://app.awm.jp/image.js/2colormixtureillusion.html) | 2 Colors mixture illusion |  | [html](https://github.com/yoya/image.js/blob/master/2colormixtureillusion.html) / [js](https://github.com/yoya/image.js/blob/master/2colormixtureillusion.js) |
| [mag](https://app.awm.jp/image.js/mag.html) | MAG Files Viewer |  | [html](https://github.com/yoya/image.js/blob/master/mag.html) / [js](https://github.com/yoya/image.js/blob/master/mag.js) |
| [copy](https://app.awm.jp/image.js/copy.html) | Copy Image (Template for Development) |  | [html](https://github.com/yoya/image.js/blob/master/copy.html) / [js](https://github.com/yoya/image.js/blob/master/copy.js) |

## Obsolute（廃止）

| デモ | 名前 | Worker | ソース |
|---|---|:-:|---|
| [median](https://app.awm.jp/image.js/median.html) | Median Filter 中央値フィルタ > ランクオーダフィルタ | ✓ | [html](https://github.com/yoya/image.js/blob/master/median.html) / [js](https://github.com/yoya/image.js/blob/master/median.js) / [worker](https://github.com/yoya/image.js/blob/master/worker/median.js) |
| [twitternocomp](https://app.awm.jp/image.js/twitternocomp.html) | Twitter No Compression Image Maker |  | [html](https://github.com/yoya/image.js/blob/master/twitternocomp.html) / [js](https://github.com/yoya/image.js/blob/master/twitternocomp.js) |
| [spectrumcube](https://app.awm.jp/image.js/spectrumcube.html) | inspired by Spectrum Cube ボツ |  | [html](https://github.com/yoya/image.js/blob/master/spectrumcube.html) / [js](https://github.com/yoya/image.js/blob/master/spectrumcube.js) |

## 一覧に載っていないページ

- 旧 URL の転送ページ: `binary.html` → [binarize](https://app.awm.jp/image.js/binarize.html)、`histogram.html` → [equalize](https://app.awm.jp/image.js/equalize.html)、`resize.html` → [rescale](https://app.awm.jp/image.js/rescale.html)
- 実験中: [keyboard.html](https://github.com/yoya/image.js/blob/master/keyboard.html)
