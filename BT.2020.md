[[Home]] > [[ColorSpace]] > [[YUV]]

# ITU-R BT.2020

4K / 8K の超高精細テレビ（UHDTV）の規格です（2012 年）。

| 項目 | 値 |
|---|---|
| 原色 R | (0.708, 0.292) … 630 nm の単色光 |
| 原色 G | (0.170, 0.797) … 532 nm の単色光 |
| 原色 B | (0.131, 0.046) … 467 nm の単色光 |
| 白色点 | [[D65]] |
| 輝度係数 | Kr = 0.2627, Kb = 0.0593 |
| ビット深度 | 10bit / 12bit |

原色がスペクトル軌跡上（単色光）にあり、[[BT.709]] よりはるかに広い色域を持ちます。

```
Y = 0.2627 R + 0.6780 G + 0.0593 B
```

## HDR (BT.2100)

HDR 映像の規格 BT.2100 は BT.2020 の原色を使い、伝達関数として PQ（SMPTE ST 2084）と HLG を定めています。色差の表現として [[ICtCp]] も定義されています。

## image.js

- [cie](https://app.awm.jp/image.js/cie.html) の色域表示（`bt2020`）
- `icc/rgb/ITUR_2100_PQ_FULL.ICC`

# 仕様

- https://www.itu.int/rec/R-REC-BT.2020
- https://www.itu.int/rec/R-REC-BT.2100

# 参考

- https://en.wikipedia.org/wiki/Rec._2020
