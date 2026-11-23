[[Home]] > [[ColorSpace]] > [[YUV]]

# YCbCr

デジタル映像・画像で使われる、輝度 Y と色差 Cb (青−輝度)・Cr (赤−輝度) の表色系です。JPEG、MPEG、H.264 / HEVC などほとんどの映像・画像圧縮で使われます。慣用的に「YUV」とも呼ばれます（[[YUV]] 参照）。

## 一般式

規格ごとの係数 Kr, Kb で決まります。R, G, B はガンマ補正済みの値（0〜1）です。

```
Y  = Kr R + (1 − Kr − Kb) G + Kb B
Cb = (B − Y) / (2 (1 − Kb))      … −0.5〜0.5
Cr = (R − Y) / (2 (1 − Kr))      … −0.5〜0.5
```

| 規格 | Kr | Kb | 用途 |
|---|---|---|---|
| [[BT.601]] | 0.299 | 0.114 | SDTV、JPEG |
| [[BT.709]] | 0.2126 | 0.0722 | HDTV |
| [[BT.2020]] | 0.2627 | 0.0593 | UHDTV |

係数の違う YCbCr として解釈すると、色がずれます（例: BT.709 の動画を BT.601 で再生すると緑・赤の色味が変わる）。

## 値の範囲

| 範囲 | 8bit の Y | 8bit の Cb, Cr | 主な用途 |
|---|---|---|---|
| リミテッド (TV / video range) | 16〜235 | 16〜240（中心 128） | 放送、動画 |
| フル (PC / full range) | 0〜255 | 0〜255（中心 128） | JPEG (JFIF) |

## JPEG (JFIF) の式

BT.601 の係数・フルレンジです。

```
Y  =  0.299   R + 0.587   G + 0.114   B
Cb = −0.1687  R − 0.3313  G + 0.5     B + 128
Cr =  0.5     R − 0.4187  G − 0.0813  B + 128

R = Y                    + 1.402   (Cr − 128)
G = Y − 0.34414 (Cb−128) − 0.71414 (Cr − 128)
B = Y + 1.772   (Cb−128)
```

## image.js

- [colorcomponent](https://app.awm.jp/image.js/colorcomponent.html) - `YCbCr (JPEG)` で成分を分解表示
- [grayscale](https://app.awm.jp/image.js/grayscale.html) - BT.601 / BT.709 の Y でグレースケール化
- `lib/color.js`: `RGB2YCbCr`, `YCbCr2RGB`

# 参考

- https://en.wikipedia.org/wiki/YCbCr
- https://www.w3.org/Graphics/JPEG/jfif3.pdf
