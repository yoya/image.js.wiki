[[Home]] > [[ColorSpace]] > [[RGB]]

# ProPhoto RGB (ROMM RGB)

Kodak が開発し、ISO 22028-2 で ROMM RGB として規格化された RGB 色空間です。写真の編集用に、実在する表面色のほぼすべてを含む広い色域を持ちます。

| 項目 | 値 |
|---|---|
| 原色 R | (0.7347, 0.2653) |
| 原色 G | (0.1596, 0.8404) |
| 原色 B | (0.0366, 0.0001) |
| 白色点 | [[D50]] |
| 伝達関数 | γ1.8（0 付近 E < 1/512 は 16×E のリニア） |

G と B の原色はスペクトル軌跡の外側にある虚色（実在しない色）です。そのため RGB 値の組によっては実在しない色になります。

## 注意

- 色域が非常に広いので、8bit では階調が足りません。16bit で扱うのが普通です。
- 白色点が D50 なので、D65 の色空間との変換には色順応（[[LMS]] 参照）が必要です。

## image.js

- [cie](https://app.awm.jp/image.js/cie.html) の色域表示（`prophoto`）
- `icc/rgb/ISO22028-2_ROMM-RGB.icc`

# 参考

- https://en.wikipedia.org/wiki/ProPhoto_RGB_color_space
