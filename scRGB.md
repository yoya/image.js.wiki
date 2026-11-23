[[Home]] > [[ColorSpace]] > [[RGB]]

# scRGB

IEC 61966-2-2:2003 で定められた、[[sRGB]] を拡張した RGB 色空間です。

- 原色と白色点は sRGB と同じ
- 値はリニア（ガンマなし）
- 0 未満や 1 を超える値を許す

負の値を使うことで sRGB の三角形の外側の色を、1 を超える値で sRGB の白より明るい色（HDR）を表せます。16bit 整数版の範囲は −0.5〜約 7.5 です。

Windows は HDR 表示の内部表現として、半精度浮動小数点（FP16）の scRGB を使っています。

- [[sRGB]] - [[scRGB]]

# 参考

- https://en.wikipedia.org/wiki/ScRGB
