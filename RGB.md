[[Home]] > [[ColorSpace]] > [[RGB]]

# RGB

赤 (R)・緑 (G)・青 (B) の光を足し合わせて色を作る加法混色の表色系です。ディスプレイやカメラ、画像ファイルの多くは RGB で色を持ちます。

「RGB」だけでは色は一意に決まりません。同じ (255, 0, 0) でも、どの赤を指すかは次の 3 つで決まります。

| 要素 | 意味 |
|---|---|
| 原色 (primaries) | R, G, B それぞれの色度（[[CIExy]] 座標） |
| 白色点 (white point) | R=G=B のときの色。多くは [[D65]] |
| 伝達関数 (transfer function) | 信号値と光の強さの関係（ガンマ、トーンカーブ） |

## 主な RGB 色空間

| 色空間 | 原色 R / G / B (x, y) | 白色点 | 伝達関数 |
|---|---|---|---|
| [[sRGB]] / [[BT.709]] | (0.640, 0.330) / (0.300, 0.600) / (0.150, 0.060) | D65 | sRGB 曲線（≒γ2.2）/ BT.709 OETF |
| [[AdobeRGB]] | (0.640, 0.330) / (0.210, 0.710) / (0.150, 0.060) | D65 | γ = 563/256 ≒ 2.2 |
| [[DCI-P3]] | (0.680, 0.320) / (0.265, 0.690) / (0.150, 0.060) | DCI 白 (0.314, 0.351) | γ2.6 |
| [[DisplayP3]] | DCI-P3 と同じ | D65 | sRGB 曲線 |
| [[BT.2020]] | (0.708, 0.292) / (0.170, 0.797) / (0.131, 0.046) | D65 | BT.2020 OETF（HDR は BT.2100 の PQ / HLG） |
| [[ProPhotoRGB]] | (0.7347, 0.2653) / (0.1596, 0.8404) / (0.0366, 0.0001) | [[D50]] | γ1.8 |
| [[scRGB]] | sRGB と同じ | D65 | リニア（負値・1 超えを許す） |

原色が作る三角形の内側が、その色空間で表せる色の範囲（色域）です。

## リニア RGB とガンマ

画像ファイルの RGB 値は、ふつう伝達関数（ガンマ）がかかった値です。光の足し算・平均（ぼかし、リサイズ、アルファ合成など）は、本来ガンマを外したリニア RGB で計算する必要があります。

```
ファイルの値 ──(ガンマを外す)──▶ リニア RGB ──(行列)──▶ CIE XYZ
```

## image.js

- [cie](https://app.awm.jp/image.js/cie.html) - 各色空間の色域を色度図に重ねて表示
- [grayscale](https://app.awm.jp/image.js/grayscale.html) - `linearGamma` でリニア RGB で計算するかを切り替えられる
- [colorcomponent](https://app.awm.jp/image.js/colorcomponent.html) - RGB の各成分を分解表示
- `lib/color.js`: `sRGB2linearRGB` / `linearRGB2sRGB`, `RGB2XYZ` / `XYZ2RGB`

# 参考

- https://en.wikipedia.org/wiki/RGB_color_model
- https://en.wikipedia.org/wiki/RGB_color_spaces
