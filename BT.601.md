[[Home]] > [[ColorSpace]] > [[YUV]]

# ITU-R BT.601

標準解像度テレビ（SDTV）のデジタル化の規格です。1982 年に CCIR 601 として制定されました。

## 輝度係数

```
Y = 0.299 R + 0.587 G + 0.114 B      (Kr = 0.299, Kb = 0.114)
```

この係数は JPEG (JFIF) の [[YCbCr]] や、多くのグレースケール変換でも使われています。

## その他の主な内容

- サンプリング周波数 13.5 MHz、4:2:2
- 8bit / 10bit のリミテッドレンジ（8bit で Y 16〜235、Cb Cr 16〜240）
- 原色は 525 本系（NTSC 地域。SMPTE 170M）と 625 本系（PAL / SECAM 地域。EBU）で別々に定義
- 伝達関数は [[BT.709]] と同じ式

| | R | G | B | 白色点 |
|---|---|---|---|---|
| 525 本系 (SMPTE 170M) | (0.630, 0.340) | (0.310, 0.595) | (0.155, 0.070) | [[D65]] |
| 625 本系 (EBU) | (0.640, 0.330) | (0.290, 0.600) | (0.150, 0.060) | [[D65]] |

## image.js

- [grayscale](https://app.awm.jp/image.js/grayscale.html) - `0.299*R+0.587*G+0.114*B // BT.601`
- [colorcomponent](https://app.awm.jp/image.js/colorcomponent.html) - `YUV (PAL) SDTV BT.601`
- `lib/color.js`: `RGB2YUV_BT601`, `lumaFromRGBA`

# 仕様

- https://www.itu.int/rec/R-REC-BT.601

# 参考

- https://en.wikipedia.org/wiki/Rec._601
