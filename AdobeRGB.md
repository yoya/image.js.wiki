[[Home]] > [[ColorSpace]] > [[RGB]]

# Adobe RGB (1998)

Adobe が 1998 年に定めた RGB 色空間です。CMYK 印刷で出せる色をなるべく含むように、[[sRGB]] より緑〜シアン方向に広い色域を持ちます。写真・印刷の分野で使われます。

| 項目 | 値 |
|---|---|
| 原色 R | (0.640, 0.330) |
| 原色 G | (0.210, 0.710) |
| 原色 B | (0.150, 0.060) |
| 白色点 | [[D65]] |
| 伝達関数 | γ = 563/256 ≒ 2.19921875（リニア部分なし） |
| 基準ディスプレイ輝度 | 160 cd/m² |

R と B の原色は sRGB と同じで、G だけが外側にあります。G の値は NTSC (1953) の緑と同じです。

## 注意

- Adobe RGB の画像を、ICC プロファイルを無視して sRGB として表示すると、彩度が低く見えます。
- 色域が広い分、8bit では階調の間隔が sRGB より粗くなります。

## image.js

- [cie](https://app.awm.jp/image.js/cie.html) の色域表示（`adobe`）
- `icc/rgb/AdobeRGB1998.icc`

# 仕様

- https://www.adobe.com/digitalimag/pdfs/AdobeRGB1998.pdf

# 参考

- https://en.wikipedia.org/wiki/Adobe_RGB_color_space
