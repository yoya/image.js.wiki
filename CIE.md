[[Home]] > [[ColorSpace]] > [[CIE]]

# CIE 表色系

CIE（国際照明委員会）が定めた、人の色の見え方にもとづく表色系です。デバイスに依存しない色の基準として、RGB や CMYK の色空間を定義するときの土台になっています。

| 年 | 表色系 | 内容 |
|---|---|---|
| 1931 | [[CIEXYZ]] - [[CIExy]] | 等色実験から作った三刺激値と色度図。すべての基準 |
| 1960 | [[CIEUCS]] (uv) | 色度図の距離を見た目の差に近づけた |
| 1964 | 10° 視野の XYZ | 広い視野（10°）の等色関数 |
| 1976 | [[CIEUCS]] (u'v'), [[CIELAB]], [[CIELUV]] | 知覚的にほぼ均等な色空間 |

[[CIELAB]] / [[CIELUV]] を極座標にしたものが [[CIELCh]]（[[CIEHLC]]）です。

```
分光分布 ──(等色関数)──▶ XYZ ──▶ xy / uv / u'v'（色度）
                          └──▶ L*a*b* / L*u*v*（均等色空間） ──▶ LCh
```

## image.js

- [cie](https://app.awm.jp/image.js/cie.html) - 画像の色を色度図（1931 xy / 1960 uv / 1976 u'v'）にプロット。等色関数（1931 2°、1964 10°、Judd-Vos 補正）と色域も切り替えられる
- [cie_ind](https://app.awm.jp/image.js/cie_ind.html) - 10° 個人別の等色関数（Stiles & Burch）
- `lib/cie.js`: 等色関数データの読み込み、色度図の描画
- `data/`: 等色関数のデータ（CSV / JSON）

# 参考

- https://en.wikipedia.org/wiki/International_Commission_on_Illumination
