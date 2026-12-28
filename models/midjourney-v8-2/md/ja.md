[English](en.md) · [简体中文](zh.md) · [繁體中文](zh-Hant.md) · **日本語** · [한국어](ko.md) · [Español](es.md) · [Français](fr.md) · [Deutsch](de.md) · [Português](pt.md) · [العربية](ar.md) · [Русский](ru.md) · [हिन्दी](hi.md)

[HTML](../html/ja.html)

# Midjourney V8.2

**1 行入れると、4 枚出てくる。**

Midjourney V8.2 は、どのプロンプトにも、1K か 2K で異なるテイクを 4 枚返します。--s、--chaos、--sref は、いつもどおり最後に書いてください。

[Studio で開く](https://cuddler.ai/studio?tab=image&imageModel=midjourney-v8.2) · [API で使う](https://platform.cuddler.ai/docs/images) · [モデルページ](https://cuddler.ai/models/midjourney-v8-2)

![黒い崖に立つ、明かりのともった白い灯台。波が霧のようになっている](https://cuddler.ai/brand/model-showcase/midjourney82-basalt-lighthouse-b81a4bb781.webp)

1 回の生成で出た 4 枚のうちの 1 枚。Cuddler で Midjourney V8.2 を使って生成。

| 1 回につき | サイズ | 参照画像 | パラメーター |
| --- | --- | --- | --- |
| **画像 4 枚** | **1K か 2K** | **最大 5 枚** | **--s、--chaos、--sref など** |

## 言葉が先、ダッシュは最後

最初のダッシュより前は、すべて画像の内容です。後ろは、Midjourney にどう描いてほしいかです。

- **シーン** *A white lighthouse on a black basalt cliff at blue hour*
- **カメラがすること** *long exposure waves turning to mist*
- **探したい細部をひとつ** *one warm window glowing*
- **Midjourney らしさの強さ** *--s 300*
- **固定の出発点** *--seed 8202*

```text
A white lighthouse on a black basalt cliff at blue hour, long exposure waves turning to mist, one warm window glowing, fine film grain --s 300 --seed 8202
```

## 短い言葉、いっぱいの机

17 語とパラメーターが 1 つ。ろうそくも、海図も、2 本目の瓶も、モデルが自分で思いついたものです。

![ガラス瓶の中の帆船と、その横の羅針盤](https://cuddler.ai/brand/model-showcase/midjourney82-ship-in-bottle-4d9d8afff7.webp)

- *A wooden sailing ship inside a glass bottle*
- *on a captain's desk*
- *brass compass*
- *dusty sunbeam*

## スタイルを控えめに、または強めに

--raw は Midjourney 自身の好みを抑え、--s は強めます。

**--raw --s 120、縦長**

![植物が垂れ下がり、らせん階段のある、コンクリートの図書館の吹き抜け](https://cuddler.ai/brand/model-showcase/midjourney82-library-atrium-dba55457a6.webp)

> Tall concrete library atrium with hanging gardens, tiny readers on spiral stairs, soft skylight, architectural photography --raw --s 120

**--raw --s 150、ポートレート**

![リネンのエプロンをつけ、工房で腕を組む陶芸家](https://cuddler.ai/brand/model-showcase/midjourney82-ceramic-artist-8c5b9cdbc5.webp)

> Editorial portrait of a ceramic artist in her fifties in a sunlit studio, clay dust floating in the window light, linen apron, 85mm lens, shallow depth of field --raw --s 150 --seed 8201

**--s 200、静物**

![ガラス瓶の中の帆船と、その横の羅針盤](https://cuddler.ai/brand/model-showcase/midjourney82-ship-in-bottle-4d9d8afff7.webp)

> A wooden sailing ship inside a glass bottle on a captain's desk, brass compass, dusty sunbeam, photoreal --s 200

**--s 300、風景**

![黒い崖に立つ、明かりのともった白い灯台。波が霧のようになっている](https://cuddler.ai/brand/model-showcase/midjourney82-basalt-lighthouse-b81a4bb781.webp)

> A white lighthouse on a black basalt cliff at blue hour, long exposure waves turning to mist, one warm window glowing, fine film grain --s 300 --seed 8202

`21:9` `16:9` `3:2` `4:3` `5:4` `1:1` `4:5` `3:4` `2:3` `9:16`

アスペクト比は 10 種類。--ar と書く代わりに、設定で選びます。

## 1 回の生成の料金

正確な料金は、生成する前に Studio に表示されます。参照画像の分も含まれています。

| サイズ | プラン | Studio（画像 1 枚） | API（1 枚あたり） |
| --- | --- | --- | --- |
| 1K | Ultra | 18 クレジット | $0.12 |
| 2K | Ultra | 26 クレジット | $0.165 |

Studio はクレジット、API は米ドルの通常価格です。 どの料金も 1 回分で、1 回に画像が 4 枚できます。

料金は 2026年12月28日 時点のものです。最新の料金は「[モデルページ](https://cuddler.ai/models/midjourney-v8-2)」で確認できます。

## まだ画風を探しているときに使う

ほかの用途には、ほかのモデルが向いています。

- ひとつのアイデアを 4 通りで：[Midjourney V8.2](https://cuddler.ai/studio?tab=image&imageModel=midjourney-v8.2)
- 看板に正確な言葉を：[Nano Banana 3](https://cuddler.ai/studio?tab=image&imageModel=nano-banana-3)
- 気に入った画像の 1 か所だけ変える：[Seedream 5.5](https://cuddler.ai/studio?tab=image&imageModel=seedream-5.5)
- 少ないクレジットで、1 枚ずつ：[Seedream 5.0 Flash](https://cuddler.ai/studio?tab=image&imageModel=seedream-5-flash)

## 前に書いたプロンプトを持ってくる

Studio を開くと Midjourney V8.2 が選ばれていて、生成する前に料金を確認できます。

[Studio で開く](https://cuddler.ai/studio?tab=image&imageModel=midjourney-v8.2) · [API で使う](https://platform.cuddler.ai/docs/images) · [モデルページ](https://cuddler.ai/models/midjourney-v8-2)
