[[Home]] > [[ColorSpace]] > [[CIE]]

# CIE LCh

[[CIELAB]] の a\*, b\* を極座標で表したものです。明度 L\*・彩度 C\*・色相角 h で、[[HSV]] のように直感的に扱えて、しかも知覚的にほぼ均等です。

```
C* = √(a*² + b*²)
h  = atan2(b*, a*)     （0〜360°）

a* = C* cos h
b* = C* sin h
```

[[CIELUV]] の u\*, v\* から同様に作る LCh(uv) もあります。区別するときは LCh(ab) / LCh(uv) と書きます。

CSS Color 4 の `lch()`、また同じ考え方で Oklab を極座標にした `oklch()` が使えます。

- [[CIELCh]] - [[CIEHLC]]

# 参考

- https://en.wikipedia.org/wiki/CIELAB_color_space#Cylindrical_model
- https://www.w3.org/TR/css-color-4/#lab-colors
