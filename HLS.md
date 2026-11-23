[[Home]] > [[ColorSpace]]

# HLS (HSL)

色相 H (Hue)・輝度 L (Lightness)・彩度 S (Saturation) で色を表す表色系です（Joblove & Greenberg, 1978）。CSS の `hsl()` はこれです。

[[HSV]] と違い、L = 0.5 で純色、L = 1 で白になります（HSV は V = 1 で純色）。白と黒を対称に扱う双六角錐です。

## RGB → HSL

R, G, B は 0〜1。H は [[HSV]] と同じ式です。

```
max = max(R, G, B),  min = min(R, G, B)

L = (max + min) / 2
S = 0                                （max = min のとき）
    (max − min) / (max + min)        （L ≤ 0.5 のとき）
    (max − min) / (2 − max − min)    （L > 0.5 のとき）
```

## HSV との関係

H は共通で、L・S は次の式で相互に変換できます。

```
V   = L + S_L × min(L, 1 − L)
S_V = 0（V = 0 のとき）, 2 × (1 − L / V)
```

- [[HSV]] - [[HLS]]

## image.js

- [colorcomponent](https://app.awm.jp/image.js/colorcomponent.html) - `HSL (HLS)` で成分を分解表示
- [saturation](https://app.awm.jp/image.js/saturation.html) - HSL の S を変えて彩度調整
- [huehist](https://app.awm.jp/image.js/huehist.html) - 色相のヒストグラム
- [grayscale](https://app.awm.jp/image.js/grayscale.html) - `(max(R,G,B)+min(R,G,B))/2 // HSL`
- `lib/color.js`: `RGB2HSL`, `HSL2RGB`

# 参考

- https://en.wikipedia.org/wiki/HSL_and_HSV
- https://www.w3.org/TR/css-color-4/#the-hsl-notation
