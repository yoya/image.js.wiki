[[Home]] > [[ColorSpace]] > [[YUV]]

# YIQ

NTSC 方式（日本・北米）のアナログカラーテレビ（1953 年）の信号です。I は橙〜青、Q は紫〜緑の軸です。

```
Y = 0.299 R + 0.587 G + 0.114 B
I = 0.596 R − 0.274 G − 0.322 B
Q = 0.211 R − 0.523 G + 0.312 B

R = Y + 0.956 I + 0.621 Q
G = Y − 0.272 I − 0.647 Q
B = Y − 1.106 I + 1.703 Q
```

[[YUV]] の UV 平面を 33° 回転したものです。人の目は I の方向（肌色に近い）の変化に敏感で Q の方向に鈍感なので、Q の帯域を I より狭くして伝送していました。

## image.js

- [colorcomponent](https://app.awm.jp/image.js/colorcomponent.html) - `YIQ (NTSC)` で成分を分解表示
- `lib/color.js`: `RGB2YIQ`, `YIQ2RGB`

# 参考

- https://en.wikipedia.org/wiki/YIQ
