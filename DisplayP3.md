[[Home]] > [[ColorSpace]] > [[RGB]]

# Display P3

Apple が定めた RGB 色空間です。[[DCI-P3]] の原色に、[[sRGB]] と同じ白色点と伝達関数を組み合わせています。iPhone・Mac のディスプレイや写真で使われ、CSS でも `color(display-p3 r g b)` で指定できます。

| 項目 | 値 |
|---|---|
| 原色 | DCI-P3 と同じ（R (0.680, 0.320) / G (0.265, 0.690) / B (0.150, 0.060)） |
| 白色点 | [[D65]] |
| 伝達関数 | sRGB と同じ |

sRGB より赤・緑の方向に広く、色域の面積は xy 色度図上で sRGB の約 1.36 倍です。

## image.js

- `icc/rgb/DisplayP3.icc`

# 参考

- https://www.w3.org/TR/css-color-4/#predefined-display-p3
- https://en.wikipedia.org/wiki/DCI-P3#P3-D65_(Display_P3)
