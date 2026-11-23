[[Home]] > [[ColorSpace]] > [[YUV]]

# YUV

明るさ（輝度）Y と、2 つの色差 U・V に分けて色を表す方式です。もともとは PAL 方式のアナログカラーテレビの信号で、白黒テレビとの互換（Y だけ見れば白黒画像）のために作られました。

```
Y = 0.299 R + 0.587 G + 0.114 B
U = 0.492 (B − Y)
V = 0.877 (R − Y)
```

## 「YUV」という言葉の使われ方

デジタル映像の分野では、[[YCbCr]] のことを慣用的に「YUV」と呼ぶことが多いです（YUV420、YUV422 などのピクセルフォーマット名）。厳密には別物で、係数・値の範囲が違います。

## 輝度と色差に分ける理由

人の目は明るさの変化には敏感で、色の変化には鈍感です。輝度と色差に分けると、色差だけ解像度を落としても見た目はほとんど変わりません（クロマサブサンプリング）。

| 表記 | 色差の解像度 |
|---|---|
| 4:4:4 | 間引きなし |
| 4:2:2 | 横 1/2 |
| 4:2:0 | 横 1/2・縦 1/2（JPEG・動画で一般的） |

## 仲間

- [[YCbCr]] - デジタル版。[[BT.601]] / [[BT.709]] / [[BT.2020]] で係数が違う
- [[YIQ]] - NTSC 方式のアナログ信号
- [[YCgCo]] - 整数演算で可逆にできる簡易版
- [[YJK]] - MSX2+ の画面モード
- [[xvYCC]] - 色域を拡張した YCC
- [[ICtCp]] - HDR 向け
- YDbDr - SECAM 方式のアナログ信号

## image.js

- [colorcomponent](https://app.awm.jp/image.js/colorcomponent.html) - `YUV (PAL) SDTV BT.601` / `HDTV BT.709`、`YDbDr (SECOM)` で成分を分解表示
- `lib/color.js`: `RGB2YUV_BT601`, `RGB2YUV_BT709`, `RGB2YDbDr`（逆変換あり）

# 参考

- https://en.wikipedia.org/wiki/Y%E2%80%B2UV
- https://en.wikipedia.org/wiki/Chroma_subsampling
