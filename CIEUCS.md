[[Home]] > [[ColorSpace]] > [[CIE]]

# CIE UCS 色度図 (uv / u'v')

UCS は Uniform Chromaticity Scale（均等色度尺度）。[[CIExy]] 色度図を射影変換して、図上の距離が見た目の色の差に近くなるようにしたものです。

## CIE 1960 uv

```
u = 4x / (−2x + 12y + 3)
v = 6y / (−2x + 12y + 3)
```

相関色温度（CCT）や、黒体軌跡からのずれ（Duv）は今もこの uv で計算します（[[LightSource]] 参照）。

## CIE 1976 u'v'

1960 uv の v を 1.5 倍したものです。均等性がさらに改善され、[[CIELUV]] の元になっています。

```
u' = 4x / (−2x + 12y + 3)  （= u）
v' = 9y / (−2x + 12y + 3)  （= 1.5 v）
```

## image.js

- [cie](https://app.awm.jp/image.js/cie.html) - `UCS uv (CIE1960)`、`UCS u'v' (CIE1976)`、`UCS uv (Judd)` の色度図
- `lib/color.js`: `xy2uv` / `uv2xy`（1960）、`xy2uava` / `uava2xy`（1976）、`xy2uv_judd` / `uv2xy_judd`

# 参考

- https://en.wikipedia.org/wiki/CIE_1960_color_space
- CIE XYZ表色系（５）：　ｕｖ色度図
  - http://www.enjoy.ne.jp/~k-ichikawa/CIEXYZ2uv.html
