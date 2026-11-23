[[Home]] > [[ColorSpace]]

# 色空間

色を数値の組で表す方法を表色系、その中で具体的な基準（原色・白色点・伝達関数など）まで決めたものを色空間と呼びます。

| 系統 | 用途 | 特徴 |
|---|---|---|
| [[RGB]] | ディスプレイ、カメラ、画像ファイル | 光の三原色の加法混色。原色・白色点・ガンマで色空間が決まる |
| [[CMYK]] | 印刷 | インキの減法混色。実際の色は印刷条件（ICC プロファイル）で決まる |
| [[YUV]] / [[YCbCr]] | 映像、JPEG、動画圧縮 | 輝度と色差に分け、色差を間引いて圧縮しやすくする |
| [[CIE]] | 色の基準、色差の計算 | 人の視覚にもとづく、デバイスに依存しない色 |
| [[HSV]] / [[HLS]] | 色を選ぶ UI | 色相・彩度・明るさで直感的に扱える。知覚的には均等でない |
| [[LMS]] | 色順応、色覚の研究 | 目の錐体の応答 |

デバイス依存の色空間（RGB, CMYK）同士の変換は、[[CIEXYZ]] や [[CIELAB]] を介して行います（ICC プロファイルによるカラーマネジメント）。白色点の違いは [[LightSource]] を参照。

## 一覧

- [[RGB]]
  - [[sRGB]]
  - [[DCI-P3]] - [[DisplayP3]]
  - [[AdobeRGB]] 
  - [[ProPhotoRGB]] - [[scRGB]]
- [[CMYK]] - [[YCCK]]
  - [[JapanColor]]
  - [[FOGRA]]
  - [[SWOP]]
  - [[GRACoL]]
- [[YUV]] - [[YCbCr]]
  - [[BT.601]]
  - [[BT.709]]
  - [[BT.2020]]
  - [[YCgCo]] - [[YIQ]]
  - [[YJK]]
  - [[xvYCC]]
  - [[ICtCp]]
- [[CIE]]
  - [[CIEXYZ]] - [[CIExy]] - [[CIEUCS]]
  - [[CIELAB]] - [[CIELUV]] - [[CIELCh]] - [[CIEHLC]]
- [[HSV]] - [[HLS]]
- [[LMS]]

# 参考

-  各種表色系の計算式
  - https://docsplayer.net/118522652-Microsoft-word-cms_colorgraphy_color_space_calc-doc.html 
    - https://s23dd11a33f4a82b1.jimcontent.com/download/version/1298162683/module/4403752558/name/CMS_Colorgraphy_Color_Space_Calc.doc
