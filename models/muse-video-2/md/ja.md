[English](en.md) · [简体中文](zh.md) · [繁體中文](zh-Hant.md) · **日本語** · [한국어](ko.md) · [Español](es.md) · [Français](fr.md) · [Deutsch](de.md) · [Português](pt.md) · [العربية](ar.md) · [Русский](ru.md) · [हिन्दी](hi.md)

[HTML](../html/ja.html)

# Muse Video 2

**一度作れば、どこへでも。**

Muse Video 2 は、720p で 4〜30 秒のクリップを必ず音声つきで作ります。始まりは、言葉、フレーム 1 枚、または最大 20 枚の画像。API では、クリップの編集や延長もできます。

[Studio で開く](https://cuddler.ai/studio?agent=idea&model=muse-video-2) · [API で使う](https://platform.cuddler.ai/docs/videos) · [モデルページ](https://cuddler.ai/models/muse-video-2)

[![毛糸で編んだ宇宙飛行士の人形が、赤い砂丘を環のある惑星に向かって歩いていく](../media/walk-poster.webp)](https://cuddler.ai/lab/one-page-media/muse-video-2/walk.mp4)

[▶ 再生](https://cuddler.ai/lab/one-page-media/muse-video-2/walk.mp4)

人形も砂漠も、画像で渡したもの。歩いているのは Muse Video 2 の仕事。

| ワンテイクの長さ | サイズ | 参照画像 | 使える人 |
| --- | --- | --- | --- |
| **4〜30 秒** | **720p、比率は 6 種類** | **最大 20 枚** | **18 歳以上のアカウント** |

## 画像のタグは、文の中の出番に置く。

@Image1 は「だれが」、@Image2 は「どこで」。マフラーも、胸のワッペンも、ブーツも、ちゃんとついてきました。

| ![苔むした丸太の上にいる、黄色いマフラーをした毛糸の宇宙飛行士の人形](../media/doll.webp) | ![環のある惑星の下、夕暮れの赤い砂丘。だれもいない](../media/dunes.webp) |
| --- | --- |
| @Image1 | @Image2 |

[![毛糸で編んだ宇宙飛行士の人形が、赤い砂丘を環のある惑星に向かって歩いていく](../media/walk-poster.webp)](https://cuddler.ai/lab/one-page-media/muse-video-2/walk.mp4)

[▶ 再生](https://cuddler.ai/lab/one-page-media/muse-video-2/walk.mp4)

「…walks along the crest of a dune in the place from @Image2…」

| 画像 | 動画 | 音声 |
| --- | --- | --- |
| **20** | **1** | **5** |

API の 1 リクエストで渡せる数です。Studio で添付するのは画像です。

## たった 1 文で、冬になる。

API での指示は「Turn @Video1 into a snowy winter night, keeping the camera move.」でした。どちらのクリップでも、人形は同じフレームで手を振ります。

[![緑の森にいる毛糸の人形の上を線が横切り、同じショットが雪の夜に変わる](../media/edit-poster.webp)](https://cuddler.ai/lab/one-page-media/muse-video-2/edit.mp4)

[▶ 再生](https://cuddler.ai/lab/one-page-media/muse-video-2/edit.mp4)

左が森、右が編集後のクリップ。フレームどうしを突き合わせて。

## それで、どうなる？続きを伝える。

これも API の機能です。新しいクリップは、元のクリップの最後のフレームから始まります。「The doll hops down from the log and walks away along the forest path, then looks back over its shoulder.」

[![人形が手を振り、追加した部分が始まると丸太から飛び降りる](../media/extend-poster.webp)](https://cuddler.ai/lab/one-page-media/muse-video-2/extend.mp4)

[▶ 再生](https://cuddler.ai/lab/one-page-media/muse-video-2/extend.mp4)

バーに、最初の 5 秒がどこで終わるかを示しています。

## 階段を上り、ガラスを拭き、灯をともす。

言葉だけから作った 8 秒。どの瞬間にもやることがあります。

[![灯台守が灯室に上がってガラスに触れ、海に向かって明かりがともる](https://platform.cuddler.ai/explore/showcases-2026-12-17-muse-video-2/muse-video-2-54b4f8a0f1/poster.webp)](https://platform.cuddler.ai/explore/showcases-2026-12-17-muse-video-2/muse-video-2-54b4f8a0f1/loop.mp4)

[▶ 再生](https://platform.cuddler.ai/explore/showcases-2026-12-17-muse-video-2/muse-video-2-54b4f8a0f1/loop.mp4)

- *climbs the last spiral step into the lamp room at dusk*：暗がりから、窓の光の中へ。
- *wipes the salt from the glass*：手が窓ガラスへ伸びる。
- *The great lamp turns on and sweeps the waves*：光の帯の下、海に注目。

## サイズは 1 つ、料金は秒単位。

すべて音声つきの 720p なので、クリップの長さがそのまま料金になります。

|  | 4 秒 | 5 秒 | 10 秒 | 15 秒 | 20 秒 | 25 秒 | 30 秒 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| **720p** | 36 クレジット | 45 クレジット | 90 クレジット | 135 クレジット | 180 クレジット | 225 クレジット | 270 クレジット |

クレジットは Studio でのクリップ 1 本分です。 Pro は最長 15 秒、それ以上は Ultra で作れます。

| サイズ | プラン | Studio（5 秒のクリップ） | API（1 秒あたり） |
| --- | --- | --- | --- |
| 720p | Pro・Ultra | 45 クレジット | $0.12 |

Studio はクレジット、API は米ドルの通常価格です。

料金は 2026年12月28日 時点のものです。最新の料金は「[モデルページ](https://cuddler.ai/models/muse-video-2)」で確認できます。

## 変えてはいけないものを、名指しする。

ここで効いているのは「Same doll, same design and colours」です。

- **だれが、どこで、何をするか** *The knitted astronaut doll from @Image1 walks along the crest of a dune in the place from @Image2, leaving tiny footprints, then stops and looks up at the ringed planet.*
- **そのまま残すもの** *Same doll, same design and colours.*
- **質感とカメラ** *Stop-motion animation look, the camera tracks alongside.*
- **音声** *Sound: wind, soft footsteps in sand.*

```text
The knitted astronaut doll from @Image1 walks along the crest of a dune in the place from @Image2, leaving tiny footprints, then stops and looks up at the ringed planet. Same doll, same design and colours. Stop-motion animation look, the camera tracks alongside. Sound: wind, soft footsteps in sand.
```

## 別のモデルを選ぶとき。

Muse Video 2 は、これからも使い続けたいキャラクターのためのモデルです。

- 1080p、または最後のフレームの指定：[Kling 4.5 Preview](https://cuddler.ai/models/kling-4-5-preview)
- 音声のまったくないクリップ：[Veo 3.1](https://cuddler.ai/models/veo-3-1)
- すべてのアカウントで使えるモデル：[Seedance 2.6](https://cuddler.ai/models/seedance-2-6)

## だれを連れて、どこへ？

Studio を開くと Muse Video 2 が選ばれていて、生成する前に料金を確認できます。

[Studio で開く](https://cuddler.ai/studio?agent=idea&model=muse-video-2) · [API で使う](https://platform.cuddler.ai/docs/videos) · [モデルページ](https://cuddler.ai/models/muse-video-2)
