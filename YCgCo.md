[[Home]] > [[ColorSpace]] > [[YUV]]

# YCgCo (YCoCg)

輝度 Y と、緑方向の色差 Cg・橙方向の色差 Co に分ける表色系です。係数が 1/2・1/4 だけなので、シフトと加減算で計算できます。

```
Y  =  R/4 + G/2 + B/4
Cg = −R/4 + G/2 − B/4
Co =  R/2       − B/2

逆変換:
t = Y − Cg
G = Y + Cg
R = t + Co
B = t − Co
```

## YCoCg-R（可逆版）

リフティングで整数のまま可逆にした変形です。Co・Cg が 1bit ずつ増えます。

```
Co = R − B
t  = B + (Co >> 1)
Cg = G − t
Y  = t + (Cg >> 1)

逆変換:
t = Y − (Cg >> 1)
G = Cg + t
B = t − (Co >> 1)
R = B + Co
```

H.264/AVC の FRExt や、HEVC のスクリーンコンテンツ符号化（SCC）などで使われます。

## image.js

- [grayscale](https://app.awm.jp/image.js/grayscale.html) - `R/4 + G/2 + B/4 // Y(CgCo)`

# 参考

- https://en.wikipedia.org/wiki/YCoCg
