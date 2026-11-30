# CSS border-shape のデモ

各デモを `border-shape` に対応したブラウザ（Chrome 147 以降など）で開いてください。各ページはビルドや外部ライブラリなしで動作します。

| デモ | 確認できること |
| --- | --- |
| [画像ボタンの比較](./demo/01/index.html) | `border-shape`、`clip-path`、`mask-image`、`clip-path` + `drop-shadow()` による同じ六角形の枠線・影・フォーカスリング |
| [フキダシ](./demo/02/index.html) | 曲線としっぽをつなぐ `shape()` の3種類のパス |
| [ビューファインダー](./demo/03/index.html) | 動く写真を切り抜く同じUIで、枠・影・切り抜きを担当する要素とCSSを比較 |
| [ツールチップ](./demo/04/index.html) | `shape()` のしっぽの位置を左・中央・右に切り替え、枠線と影が輪郭に追従することを確認 |
| [枠付きフキダシの比較](./demo/05/index.html) | [旧記事の三角つまみ](https://ics-creative.github.io/240425_fukidashi/01-06/)と `border-shape` で、`box-shadow` の描画を比較 |
| [横並びナビゲーション](./demo/06/index.html) | 斜めの境界でつながるナビ項目に沿った枠線とフォーカスリング |

## 素材

[砂浜の画像](./demo/01/beach.webp)は、このデモ用に OpenAI の ImageGen で生成した画像です。

> Photorealistic editorial photo for a CSS demo image card. Square crop. A quiet sandy beach at sunrise, seen from the shore, a low golden sun over the ocean to the left of center, soft bands of peach and lavender clouds, slate-blue surf and white foam washing onto the sand in the foreground. Natural colors and believable camera detail. Full bleed image, no border, no text, no people, no objects.

枠付きフキダシの比較では、Google Fontsから [Zen Maru Gothic（SIL Open Font License 1.1）](https://github.com/google/fonts/blob/main/ofl/zenmarugothic/OFL.txt) を読み込んでいます。
