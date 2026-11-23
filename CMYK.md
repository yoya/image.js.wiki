[[Home]] > [[ColorSpace]] > [[CMYK]]

# CMYK

シアン (C)・マゼンタ (M)・イエロー (Y)・ブラック (K) のインキで色を作る、印刷用の表色系です。インキが光を吸収する減法混色で、インキを重ねるほど暗くなります。

## K（墨）を使う理由

理屈では C+M+Y で黒になりますが、実際のインキでは濁った茶色になります。そこで黒インキ K を加えます。

- 締まった黒が出る
- 細い文字が版ずれでにじまない
- インキの総量（TAC: Total Area Coverage）を抑えられる（乾きやすく、コストも下がる）

CMY の共通成分を K に置き換える量（UCR / GCR）によって、同じ色でも CMYK の値は何通りもあります。

## RGB との変換

単純な式（インキの特性を考えない近似）:

```
K = 1 − max(R, G, B)
C = (1 − R − K) / (1 − K)
M = (1 − G − K) / (1 − K)
Y = (1 − B − K) / (1 − K)
```

実際の印刷物の色は、用紙・インキ・印刷機で決まります。正確な変換には印刷条件ごとの ICC プロファイルを使います。代表的な印刷条件:

- [[JapanColor]] - 日本
- [[FOGRA]] - 欧州
- [[SWOP]] - 米国（輪転）
- [[GRACoL]] - 米国（枚葉）

JPEG では CMYK を [[YCCK]] に変換して保存することがあります。

## image.js

- [colorcomponent](https://app.awm.jp/image.js/colorcomponent.html) - `CMYK (naive)` / `CMY (naive)` で上の単純な式による分解を表示
- [halftone](https://app.awm.jp/image.js/halftone.html) - CMYK の網点
- [lcms](https://app.awm.jp/image.js/lcms.html) - ICC プロファイルを使った RGB ↔ CMYK 変換
- `lib/color.js`: `RGB2CMYK`, `CMYK2RGB`, `RGB2CMY`
- `icc/cmyk/` に各印刷条件のプロファイル

# 参考

- https://en.wikipedia.org/wiki/CMYK_color_model
