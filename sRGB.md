[[Home]] > [[ColorSpace]] > [[RGB]]

# sRGB

1996 年に HP と Microsoft が提案し、IEC 61966-2-1:1999 として規格化された RGB 色空間です。Web・OS・一般的な画像の事実上の標準で、色空間の指定がない画像は sRGB とみなされるのが普通です。

| 項目 | 値 |
|---|---|
| 原色 R | (0.640, 0.330) |
| 原色 G | (0.300, 0.600) |
| 原色 B | (0.150, 0.060) |
| 白色点 | [[D65]] (0.3127, 0.3290) |
| 基準ディスプレイ輝度 | 80 cd/m² |

原色と白色点は [[BT.709]] と同じです。違うのは伝達関数です。

## 伝達関数

値は 0〜1 に正規化したもの。

```
sRGB → リニア:
  C ≤ 0.04045 :  L = C / 12.92
  それ以外     :  L = ((C + 0.055) / 1.055) ^ 2.4

リニア → sRGB:
  L ≤ 0.0031308 : C = 12.92 × L
  それ以外       : C = 1.055 × L ^ (1/2.4) − 0.055
```

全体としてはおおよそ γ2.2 のカーブになります。

## CIE XYZ との変換

リニア sRGB と [[CIEXYZ]]（D65、Y=1 が白）の変換行列です。

```
X = 0.4124 R + 0.3576 G + 0.1805 B
Y = 0.2126 R + 0.7152 G + 0.0722 B
Z = 0.0193 R + 0.1192 G + 0.9505 B
```

Y の行が BT.709 の輝度係数と一致します。

## image.js

- `lib/color.js`: `sRGB2linearRGB`, `linearRGB2sRGB`, `sRGB2XYZ`, `XYZ2sRGB`
- [cie](https://app.awm.jp/image.js/cie.html) の色域表示（`srgb`）
- `icc/rgb/sRGB_LittleCMS1.icc`（[lcms](https://app.awm.jp/image.js/lcms.html) の入力プロファイル）

# 仕様

- http://www.color.org/srgb.pdf
- https://webstore.iec.ch/publication/6169 (IEC 61966-2-1:1999)

# 参考

- http://www.color.org/srgb04.xalter
- https://en.wikipedia.org/wiki/SRGB

- sRGB/WinColor for LCD
  - https://home.jeita.or.jp/upload_file/20130502144049_dAUvIBrw3n.pdf
