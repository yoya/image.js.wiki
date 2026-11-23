[[Home]] > [[ColorSpace]] > [[CIE]]

# CIE xy 色度図

[[CIEXYZ]] から明るさを除いて、色味（色度）だけを 2 次元で表したものです。

```
x = X / (X + Y + Z)
y = Y / (X + Y + Z)
```

明るさ Y と組み合わせた xyY で、元の XYZ に戻せます。

```
X = (x / y) Y
Z = ((1 − x − y) / y) Y
```

## 色度図の見方

- 外周の馬蹄形の曲線（スペクトル軌跡）が単色光。380 nm〜700 nm 付近まで並ぶ
- 両端を結ぶ直線（純紫軌跡）が赤と青の混色
- 人が見える色はすべてこの内側
- 2 色を混ぜた色は、その 2 点を結ぶ直線上にある。RGB 色空間の色域は原色を結ぶ三角形になる（[[RGB]] 参照）

xy 色度図は距離が見た目の差に比例しません（緑の領域が広すぎる）。これを改善したのが [[CIEUCS]] です。

## image.js

- [cie](https://app.awm.jp/image.js/cie.html) - 画像の色を xy 色度図にプロット（`CIE xy (CIE1931)`）。sRGB・Adobe RGB・DCI-P3・BT.2020 などの色域も表示
- `lib/color.js`: `XYZ2xy`, `xy2XYZ`

# 参考

- CIE1931xyz色度図
  - http://yamatyuu.net/other/color/cie1931xyzrgb/xyz.html
