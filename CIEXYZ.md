[[Home]] > [[ColorSpace]] > [[CIE]]

# CIE XYZ (CIE 1931)

1931 年に CIE が定めた、色を 3 つの値 X, Y, Z（三刺激値）で表す表色系です。人が見分けられるすべての色を正の値で表せ、色の計算の基準になっています。

## 成り立ち

Wright と Guild の等色実験（3 つの単色光 700 / 546.1 / 435.8 nm を混ぜて、テスト光と同じ色に見えるようにする）から、まず CIE RGB 表色系が作られました。ただし CIE RGB では一部の色で負の値が必要になります。そこで、

- すべての色が正の値になる
- Y が明るさ（輝度）そのものになる

ように線形変換したのが XYZ です。X, Z の原色は実在しない虚色です。

## 等色関数

波長 λ ごとの x̄(λ), ȳ(λ), z̄(λ) を等色関数といい、光の分光分布 S(λ) から XYZ を求めます。

```
X = k ∫ S(λ) x̄(λ) dλ
Y = k ∫ S(λ) ȳ(λ) dλ
Z = k ∫ S(λ) z̄(λ) dλ
```

ȳ は明るさの感度（標準比視感度 V(λ)）と同じです。視野角 2° の 1931 年版と、10° の 1964 年版があります。

## sRGB との変換

リニア sRGB（[[D65]]）との変換は [[sRGB]] を参照。

## image.js

- `data/ciexyz31.*`（1931 2°）、`data/ciexyz64.*`（1964 10°）、`data/ciexyzjv.*`（Judd-Vos 補正）
- [cie](https://app.awm.jp/image.js/cie.html) - 等色関数のグラフと色度図
- [grayscale](https://app.awm.jp/image.js/grayscale.html) - `RGB2XYZ([R,G,B])[1] // CIE-XYZ (linear)`（XYZ の Y でグレースケール化）
- `lib/color.js`: `RGB2XYZ`, `XYZ2RGB`, `sRGB2XYZ`, `XYZ2sRGB`, `XYZ2xy`, `xy2XYZ`

# 参考

- https://en.wikipedia.org/wiki/CIE_1931_color_space

- CIE XYZ表色系（９）：　XYZ-RGB の変換式 と カラートライアングル
   - http://www.enjoy.ne.jp/~k-ichikawa/CIEXYZ_RGB.html
