[[Home]] > [[ColorSpace]] > [[CMYK]]

# YCCK

[[CMYK]] 画像を JPEG で圧縮するときの色変換です。CMY の 3 成分を RGB とみなして [[YCbCr]] に変換し、K はそのまま残します。

```
(C, M, Y, K) → R = 1−C, G = 1−M, B = 1−Y → YCbCr に変換 → (Y, Cb, Cr, K)
```

明るさ成分と色成分に分けることで、RGB の JPEG と同じく色差成分を強く圧縮（間引き）できます。

## JPEG での判別

Adobe の APP14 マーカーの `transform` フラグで判別します。

| transform | 3 成分 | 4 成分 |
|---|---|---|
| 0 | RGB | CMYK |
| 1 | YCbCr | - |
| 2 | - | YCCK |

Adobe 製品が書き出す CMYK / YCCK の JPEG は、値が反転して（インキ量 0 が 255 として）保存されていることが多く、読み込み側で反転が必要です。

## image.js

- [jpegmeta](https://app.awm.jp/image.js/jpegmeta.html) - JPEG のマーカー（APP14 を含む）を表示

# 参考

- https://en.wikipedia.org/wiki/JPEG#Color_space_transformation
