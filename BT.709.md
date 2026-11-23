[[Home]] > [[ColorSpace]] > [[YUV]]

# ITU-R BT.709

ハイビジョン（HDTV）の規格です（1990 年）。原色・白色点は [[sRGB]] と同じです。

| 項目 | 値 |
|---|---|
| 原色 R | (0.640, 0.330) |
| 原色 G | (0.300, 0.600) |
| 原色 B | (0.150, 0.060) |
| 白色点 | [[D65]] |
| 輝度係数 | Kr = 0.2126, Kb = 0.0722 |

```
Y = 0.2126 R + 0.7152 G + 0.0722 B
```

## 伝達関数

カメラ側の OETF（光 L → 信号 V。0〜1）:

```
L < 0.018 :  V = 4.5 L
それ以外   :  V = 1.099 L ^ 0.45 − 0.099
```

ディスプレイ側の EOTF は別規格 BT.1886 で、おおよそ γ2.4 です。カメラとディスプレイのカーブが逆関数になっていないのは、暗い視聴環境で見やすくするための意図的なものです。

## image.js

- [grayscale](https://app.awm.jp/image.js/grayscale.html) - `0.2126*R+0.7152*G+0.0722*B // BT.709`
- [colorcomponent](https://app.awm.jp/image.js/colorcomponent.html) - `YUV (PAL) HDTV BT.709`
- `lib/color.js`: `RGB2YUV_BT709`

# 仕様

- https://www.itu.int/rec/R-REC-BT.709
- https://www.itu.int/rec/R-REC-BT.1886

# 参考

- https://en.wikipedia.org/wiki/Rec._709
