[[Home]] > [[ColorSpace]] > [[CIE]]

# CIE L\*a\*b\* (CIELAB)

1976 年に CIE が定めた、知覚的にほぼ均等な色空間です。L\* が明度（0 = 黒〜100 = 白）、a\* が赤（+）〜緑（−）、b\* が黄（+）〜青（−）の軸です。物体色（印刷・塗料など）の色の管理や色差の計算に広く使われ、ICC プロファイルの接続空間（PCS）にも使われます。

## XYZ → L\*a\*b\*

Xn, Yn, Zn は白色点の XYZ（ICC では [[D50]]）です。

```
L* = 116 f(Y/Yn) − 16
a* = 500 (f(X/Xn) − f(Y/Yn))
b* = 200 (f(Y/Yn) − f(Z/Zn))

f(t) = t^(1/3)                     （t > (6/29)³ のとき）
       t / (3 (6/29)²) + 4/29      （それ以外）
```

立方根は、人の明るさの感じ方が光の量に比例しない（暗い側で敏感）ことを近似しています。

## 色差

2 色の差は L\*a\*b\* 空間でのユークリッド距離 ΔE\*ab で表します。

```
ΔE*ab = √(ΔL*² + Δa*² + Δb*²)
```

ΔE\*ab ≒ 1 が、並べて見てやっと分かる程度の差の目安です。CIELAB もまだ完全には均等でない（青の領域など）ため、補正した ΔE94、CIEDE2000（ΔE00）が作られています。

極座標で表したものが [[CIELCh]] です。

## 関連

- R.S.Hunter の Lab（Hunter Lab, 1948）は CIELAB の前身にあたる別の色空間で、式が異なります。

# 参考

- https://en.wikipedia.org/wiki/CIELAB_color_space

- 色度図の改良（Ｌａｂ色空間）
   - https://sunatsubu.at.webry.info/201301/article_5.html

- 各種表色系の計算式
   - https://s23dd11a33f4a82b1.jimcontent.com/download/version/1298162683/module/4403752558/name/CMS_Colorgraphy_Color_Space_Calc.doc
