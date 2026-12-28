[English](en.md) · [简体中文](zh.md) · [繁體中文](zh-Hant.md) · **日本語** · [한국어](ko.md) · [Español](es.md) · [Français](fr.md) · [Deutsch](de.md) · [Português](pt.md) · [العربية](ar.md) · [Русский](ru.md) · [हिन्दी](hi.md)

[HTML](../html/ja.html)

# Qwen Image 3

**漢字は 2 文字。あとは余白。**

Qwen Image 3 は、筆の運びまで含めて、中国語を画像の中に書きます。すべてのプランで使えます。

[Studio で開く](https://cuddler.ai/studio?tab=image&imageModel=qwen-image-3) · [API で使う](https://platform.cuddler.ai/docs/images)

![筆文字の「山月」、月、白い花瓶、カエデの枝](https://platform.cuddler.ai/explore/showcases-2026-10-11/qwen-image-3-53bfcef746/poster.webp)

Cuddler で Qwen Image 3 を使って生成。「山月」は、山の月という意味。

| サイズ | 参照画像 | シード | プラン |
| --- | --- | --- | --- |
| **1K か 2K** | **最大 3 枚** | **対応** | **すべてのプラン** |

## どれにも、自分の居場所がある

プロンプトでは、月は右上、文字は左というように、それぞれの場所を決めました。

![筆文字の「山月」、月、白い花瓶、カエデの枝](https://platform.cuddler.ai/explore/showcases-2026-10-11/qwen-image-3-53bfcef746/poster.webp)

- *black Chinese brush calligraphy reads exactly "山月"*
- *a tiny vermilion square seal below*
- *A luminous round moon occupies the upper right*
- *a delicate white porcelain moon vase*
- *a small red maple branch*

## 正確な文字を引用符に入れる

何を書くか、何で書くか、そしてほかには何も書かないことを伝えます。

- **文字** *reads exactly "山月"*
- **書く道具** *black Chinese brush calligraphy*
- **まわりの余白** *Minimal balanced negative space*
- **制限** *no other writing*

```text
A refined Chinese editorial poster, wide 16:9 landscape: a delicate white porcelain moon vase beside a small red maple branch on textured warm rice paper. A luminous round moon occupies the upper right. On the left, beautifully legible black Chinese brush calligraphy reads exactly "山月" with a tiny vermilion square seal below. Minimal balanced negative space, traditional ink wash blended with precise modern product photography, no other writing.
```

## 画像を 3 枚渡し、シードは固定する

参照画像を使うと、商品や顔を新しいシーンに引き継げます。シードを固定すれば、出発点を保ったまま 1 語だけ変えられます。

| 参照画像 |
| --- |
| **3** |

`16:9` `4:3` `1:1` `3:4` `9:16`

API では 5 種類の比率。

## 画像 1 枚の料金

正確な料金は、生成する前に Studio に表示されます。

| サイズ | プラン | Studio（画像 1 枚） | API（1 枚あたり） |
| --- | --- | --- | --- |
| 1K | すべてのプラン | 6 クレジット | $0.0323 |
| 2K | Plus・Pro・Ultra | 6 クレジット | $0.0323 |

Studio はクレジット、API は米ドルの通常価格です。 テキストだけの場合の料金です。API では、参照画像も 1 枚ごとに課金されます。

料金は 2026年12月28日 時点のものです。最新の料金は「[cuddler.ai/models](https://cuddler.ai/models)」で確認できます。

## 画像に中国語を入れるときに使う

ほかの用途には、ほかのモデルが向いています。

- 画像の中の中国語の文字：[Qwen Image 3](https://cuddler.ai/studio?tab=image&imageModel=qwen-image-3)
- 文字が何行も入ったポスター：[Ideogram 4.6](https://cuddler.ai/studio?tab=image&imageModel=ideogram-4.6)
- 4K、またはもっと多くの参照画像：[Seedream 5](https://cuddler.ai/studio?tab=image&imageModel=seedream-5)
- 文字のループ、または SVG：[GPT Image 2.6](https://cuddler.ai/studio?tab=image&imageModel=gpt-image-2.6-sunburst)

## どの 2 文字にする？

Studio を開くと Qwen Image 3 が選ばれていて、生成する前に料金を確認できます。

[Studio で開く](https://cuddler.ai/studio?tab=image&imageModel=qwen-image-3) · [API で使う](https://platform.cuddler.ai/docs/images)
