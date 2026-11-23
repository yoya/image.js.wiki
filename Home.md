**image.js** は、ブラウザだけで動く画像処理のデモ集です。画像をページにドロップすると、その場で処理結果を確認できます。幾何変換・フィルタ・色変換・色度図・ファイル形式の解析など 90 以上のページがあります。

- デモ: https://app.awm.jp/image.js/
- リポジトリ: https://github.com/yoya/image.js

# image.js

- [[Usage]] — 使い方（画像の読み込み、パラメータ、設定の URL 共有）
- [[Tools]] — 全ページの一覧
- [[Development]] — 開発ガイド（ローカル実行、ディレクトリ構成、ページの作り方、Web Worker）
- [[Library]] — 共通ライブラリ `lib/*.js` の一覧

# 色の基礎知識

image.js の色関連ページの背景になる資料です。

- [[ColorSpace]]
  - [[RGB]] - [[sRGB]] - [[AdobeRGB]]
  - [[CMYK]] - [[YCCK]]
  - [[YUV]] - [[YCbCr]]
  - [[CIE]]
    - [[CIEXYZ]] - [[CIExy]] - [[CIEUCS]]
    - [[CIELAB]] - [[CIELUV]]
  - [[HSV]] - [[HLS]]
- [[LightSource]]
  - [[D65]] - [[D50]]

# 関連ライブラリ

- [lcms.js](https://github.com/yoya/lcms.js/wiki) - Little-CMS (ICC カラーマネジメント) の JavaScript / WebAssembly 版
