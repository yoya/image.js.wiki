[[Home]] > [[ColorSpace]]

# HSV (HSB)

色相 H (Hue)・彩度 S (Saturation)・明度 V (Value) で色を表す表色系です（Alvy Ray Smith, 1978）。B (Brightness) と呼ぶ製品もあります。カラーピッカーなど、人が色を選ぶ UI でよく使われます。

RGB 立方体を、黒から白への対角線を軸にして見た六角錐とみなしたものです。

## RGB → HSV

R, G, B は 0〜1、H は 0〜360°。

```
max = max(R, G, B),  min = min(R, G, B)

V = max
S = (max − min) / max        （max = 0 のときは 0）
H = 60 × (G − B) / (max − min)        … max が R のとき（負なら +360）
    60 × (B − R) / (max − min) + 120  … max が G のとき
    60 × (R − G) / (max − min) + 240  … max が B のとき
    0（max = min のとき）
```

V = 1, S = 1 が原色・純色、S = 0 が無彩色（グレー）です。

## 注意

[[RGB]] を座標変換しただけなので、知覚的に均等ではありません。たとえば V が同じでも、黄色は青よりずっと明るく見えます。明るさを保って色を扱うなら [[CIELAB]] / [[CIELCh]] を使います。

- [[HSV]] - [[HLS]]

## image.js

- [colorcomponent](https://app.awm.jp/image.js/colorcomponent.html) - `HSV (HSB)` で成分を分解表示
- [saturation](https://app.awm.jp/image.js/saturation.html) - HSV の S を変えて彩度調整
- [grayscale](https://app.awm.jp/image.js/grayscale.html) - `max(R,G,B) // HSV`
- `lib/color.js`: `RGB2HSV`, `HSV2RGB`

# 参考

- https://en.wikipedia.org/wiki/HSL_and_HSV
