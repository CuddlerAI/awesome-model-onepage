[English](en.md) · [简体中文](zh.md) · [繁體中文](zh-Hant.md) · **日本語** · [한국어](ko.md) · [Español](es.md) · [Français](fr.md) · [Deutsch](de.md) · [Português](pt.md) · [العربية](ar.md) · [Русский](ru.md) · [हिन्दी](hi.md)

[HTML](../html/ja.html)

# MAGI-2

**30 秒、だれも「カット」と言わない。**

MAGI-2 は、1080p で 4〜30 秒のワンテイクを作ります。声も、その場の音も、映像も、同じ 1 回のレンダリングから生まれます。

[Studio で開く](https://cuddler.ai/studio?agent=idea&model=magi-2) · [API で使う](https://platform.cuddler.ai/docs/videos) · [モデルページ](https://cuddler.ai/models/magi-2)

[![ワンテイクの映像。黄色いレインコートの女性が夜市に入り、麺のどんぶりを受け取り、味わって、カメラに話しかける](../media/walk-poster.webp)](https://cuddler.ai/lab/one-page-media/magi-2/walk.mp4)

[▶ 再生](https://cuddler.ai/lab/one-page-media/magi-2/walk.mp4)

MAGI-2 で作った 30 秒のワンテイク。音声も一緒に生成したものです。音声をオンにしてください。0:10 で会話が始まります。

| ワンテイクの長さ | サイズ | 始め方 | 音声 |
| --- | --- | --- | --- |
| **4〜30 秒** | **1080p、比率は 6 種類** | **テキスト、最初のフレーム、最初と最後のフレーム** | **セリフ、効果音、音楽も一緒に生成** |

## プロンプトに 4 つの場面、テイクにも 4 つの場面。

プロンプトでは、数秒ごとの区間にやることを 1 つずつ割り当てています。テイクはその順番をたどり、最初のひと口と最後のセリフは、指定した時刻に近いところへ来ました。

[![ワンテイクの映像。黄色いレインコートの女性が夜市に入り、麺のどんぶりを受け取り、味わって、カメラに話しかける](../media/walk-poster.webp)](https://cuddler.ai/lab/one-page-media/magi-2/walk.mp4)

[▶ 再生](https://cuddler.ai/lab/one-page-media/magi-2/walk.mp4)

- `0:00` *The camera follows close behind a young woman in a yellow raincoat as she walks into the market* 指定は 0:00 から。
- `0:07` *The cook slides a bowl across the counter* 指定は 0:06 から。料理人が話すのは 0:10。
- `0:14` *The camera arcs around to her face as she takes the first bite* 指定は 0:14 から。同じショットのまま、正面へ回り込んでいる。
- `0:21` *She turns, looks straight into the lens, lifts the bowl a little* 指定は 0:22 から。「You should try this.」
- `0:26` *The camera slowly pulls back and rises to show the whole glowing street* 上へ昇り、屋台の屋根を越えていく。

## セリフを引用符に入れる。だれかが言う。

ブルドッグは 1 枚の静止画から始まり、少女はゼロから言葉で書いたものです。

[![グレーのスーツを着たブルドッグが、食事の席でコック帽の小さなクマに話しかけている](../media/dinner-poster.webp)](https://cuddler.ai/lab/one-page-media/magi-2/dinner.mp4)

[▶ 再生](https://cuddler.ai/lab/one-page-media/magi-2/dinner.mp4)

- `0:01` 英語：**My compliments to the chef.** シェフに賛辞を。 指示は「a deep, dry voice」。まず、口の中のものを食べ終える。

[![アニメ調の絵。銀髪に赤いマフラーの少女が、駅のホームで振り向いて話す](../media/platform-poster.webp)](https://cuddler.ai/lab/one-page-media/magi-2/platform.mp4)

[▶ 再生](https://cuddler.ai/lab/one-page-media/magi-2/platform.mp4)

- `0:04` 英語：**You’re late. I saved you a seat.** 遅かったね。席、取っておいたよ。 手描き調、縦画面、10 秒。電車が通り過ぎ、少女が振り向き、話し終えてからドアが開く。

## これが通り。これが時計。さあ、つないで。

共通点のない画像が 2 枚、つなぐ時間は 5 秒。カメラは自力で窓までたどり着きますが、真ん中あたりの通り抜ける瞬間は、やわらかいディゾルブです。

| ![濡れた石畳の通りに、青緑色の店先と赤い自転車](https://platform.cuddler.ai/explore/showcases-2026-10-16/vidu-q4-preview-9125f6f534/input.jpg) | ![ふたの開いた金色の懐中時計。中に小さな天文台がある](https://platform.cuddler.ai/explore/showcases-2026-10-17/runway-gen4-turbo-4f160be619/input.jpg) |
| --- | --- |
| 最初のフレーム | 最後のフレーム |

[![雨の通りから店の窓を抜け、机の上の懐中時計へと視点が動く](../media/window-poster.webp)](https://cuddler.ai/lab/one-page-media/magi-2/window.mp4)

[▶ 再生](https://cuddler.ai/lab/one-page-media/magi-2/window.mp4)

返ってきたクリップ。雨音が薄れて、時計の音に変わる。

## 料金は 1 秒単位、最長 30 秒。

サイズは 1080p の 1 種類なので、料金を動かすのは長さだけです。

|  | 4 秒 | 5 秒 | 10 秒 | 15 秒 | 20 秒 | 25 秒 | 30 秒 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| **1080p** | 44 クレジット | 55 クレジット | 110 クレジット | 165 クレジット | 220 クレジット | 275 クレジット | 330 クレジット |

クレジットは Studio でのクリップ 1 本分、音声込みです。 Pro は最長 15 秒、それ以上は Ultra で作れます。

| サイズ | プラン | Studio（5 秒のクリップ） | API（1 秒あたり） |
| --- | --- | --- | --- |
| 1080p | Pro・Ultra | 55 クレジット | $0.12 |

Studio はクレジット、API は米ドルの通常価格です。

`21:9` `16:9` `4:3` `1:1` `3:4` `9:16`

6 種類とも 1080p。

料金は 2026年12月28日 時点のものです。最新の料金は「[モデルページ](https://cuddler.ai/models/magi-2)」で確認できます。

## 香盤表のように書く。

30 秒のテイクに使ったプロンプトの全文です。最初にルール、次に 4 つの時間帯、最後に音声。

- **ルールと場所** *One continuous 30-second shot, single take, no cuts. A night market street just after rain, neon signs reflected in puddles, photorealistic.*
- **歩いて入る** *0:00-0:06 - The camera follows close behind a young woman in a yellow raincoat as she walks into the market; steam rises from food stalls on both sides.*
- **話す** *0:06-0:14 - She stops at a noodle stall. The cook slides a bowl across the counter and says: "Extra spicy, like always." She laughs and answers: "You remember."*
- **味わう** *0:14-0:22 - The camera arcs around to her face as she takes the first bite and her eyes widen; a paper lantern sways above her.*
- **こちらに話して、去る** *0:22-0:30 - She turns, looks straight into the lens, lifts the bowl a little and says: "You should try this." The camera slowly pulls back and rises to show the whole glowing street.*
- **聞こえるもの** *Sound: sizzling woks, crowd murmur, water dripping from awnings, their voices, soft distant music.*

```text
One continuous 30-second shot, single take, no cuts. A night market street just after rain, neon signs reflected in puddles, photorealistic.
0:00-0:06 - The camera follows close behind a young woman in a yellow raincoat as she walks into the market; steam rises from food stalls on both sides.
0:06-0:14 - She stops at a noodle stall. The cook slides a bowl across the counter and says: "Extra spicy, like always." She laughs and answers: "You remember."
0:14-0:22 - The camera arcs around to her face as she takes the first bite and her eyes widen; a paper lantern sways above her.
0:22-0:30 - She turns, looks straight into the lens, lifts the bowl a little and says: "You should try this." The camera slowly pulls back and rises to show the whole glowing street.
Sound: sizzling woks, crowd murmur, water dripping from awnings, their voices, soft distant music.
```

## 別のモデルを選ぶとき。

MAGI-2 は、人が話す長いワンテイクのためのモデルです。

- 顔や商品の参照画像をセットで使う：[Seedance 2.6](https://cuddler.ai/models/seedance-2-6)
- 小さめのサイズで手早く下書き：[Kling 4.0 Flash](https://cuddler.ai/models/kling-4-0-flash)
- Plus プランから、最長 15 秒のクリップ：[Seedance 2.0](https://cuddler.ai/models/seedance-2-0)

## 持ち時間は 30 秒。最初に話すのはだれ？

Studio を開くと MAGI-2 が選ばれていて、生成する前に料金を確認できます。

[Studio で開く](https://cuddler.ai/studio?agent=idea&model=magi-2) · [API で使う](https://platform.cuddler.ai/docs/videos) · [モデルページ](https://cuddler.ai/models/magi-2)
