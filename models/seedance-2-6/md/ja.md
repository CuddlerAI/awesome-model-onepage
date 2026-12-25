[English](en.md) · [简体中文](zh.md) · [繁體中文](zh-Hant.md) · **日本語** · [한국어](ko.md) · [Español](es.md) · [Français](fr.md) · [Deutsch](de.md) · [Português](pt.md) · [العربية](ar.md) · [Русский](ru.md) · [हिन्दी](hi.md)

[HTML](../html/ja.html)

# Seedance 2.6 · 30 秒をワンカットで

**ByteDance の動画モデル**

配達員が 1 人、光る荷物が 1 つ、テキストのプロンプトが 1 本。この 30 秒は、Seedance 2.6 が音声ごと一度に生成しました。編集もつなぎもありません。

[Studio で開く](https://cuddler.ai/studio/prompt/new?modelId=seedance-2.6) · [API を使う](https://platform.cuddler.ai/docs/videos)

[![30 秒の長回し。配達員がガレージのスロープを出て、夜の市場を抜け、灯台まで走る](../media/take.webp)](https://cuddler.ai/brand/blog/seedance26-thirty-second-take-1b48123b55.mp4)

[▶ 再生](https://cuddler.ai/brand/blog/seedance26-thirty-second-take-1b48123b55.mp4)

- 0:00 **ガレージのスロープ** · ライダーを正面から、後ろへ下がりながら
- 0:04 **夜の市場** · 屋台の間を後ろ向きに抜ける
- 0:08 **まだ市場の中** · 距離をとり、ヘッドライトが現れる
- 0:13 **岸壁** · ライダーを先に行かせ、背後へ回る
- 0:20 **灯台** · バイクが止まり、横へ流れる
- 0:25 **走ってきた道のすべて** · 荷物を掲げ、カメラが遠ざかる

| ワンテイクの長さ | 解像度 | 参照素材 | 音声 |
| --- | --- | --- | --- |
| 4〜30 秒 | 720p と 1080p、API では 4K も | 画像 30 枚、動画 10 本、音声 10 本 | 映像と同じレンダリングで生成 |

## カメラの指示 · 3 つの指示を、書いた順に

1 つの文に、カメラの動きは 1 つだけ。

[![バイクの配達員がトンネルを抜け、海にかかる橋へ出る](../media/tunnel.webp)](https://cuddler.ai/brand/model-showcase/seedance26-tunnel-bridge-5b567d9e5b.mp4)

[▶ 再生](https://cuddler.ai/brand/model-showcase/seedance26-tunnel-bridge-5b567d9e5b.mp4)

1. Chase low behind the rear wheel through a long tunnel, close enough to see water lift off the tyre while the ceiling lights streak past.<br>長いトンネルの中、後輪のすぐ後ろを低く追う。タイヤが跳ね上げる水が見えるほど近く、天井の灯りが流れていく。
2. Rise over the rider's shoulder as the tunnel mouth grows, until the road ahead fills the frame.<br>トンネルの出口が大きくなるにつれてライダーの肩越しに上がり、前方の道が画面を満たす。
3. Open onto the sea: the walls fall away, the bridge cables fan out, gulls scatter from the rail and a golden haze lies on the water at sunrise.<br>海へ開ける。壁が消え、橋のケーブルが広がり、カモメが欄干から飛び立ち、日の出の金色のもやが水面に漂う。

## 動き · 原因のあるアクション

このプロンプトに「ダイナミック」という言葉はありません。書いたのは、なぜそれが起こるのか。ストラップが外れ、だから荷物が滑り、だからライダーが手を伸ばします。

[![配達員がバイクで濡れた屋上から屋上へ飛び、落ちかけた荷物をつかむ](../media/jump.webp)](https://cuddler.ai/brand/model-showcase/seedance26-roof-jump-3f13f10402.mp4)

[▶ 再生](https://cuddler.ai/brand/model-showcase/seedance26-roof-jump-3f13f10402.mp4)

| ![](../media/jump-1.webp) | ![](../media/jump-2.webp) | ![](../media/jump-3.webp) | ![](../media/jump-4.webp) | ![](../media/jump-5.webp) |
| --- | --- | --- | --- | --- |
| 1. タイヤが路面をつかみ、バイクが屋上の端を離れる | 2. ストラップが外れ、荷物が滑る | 3. 片手でハンドル、もう片方の手でつかむ | 4. 両輪が向かいの屋上に着地する | 5. タイヤの下から水がはじける |

## 演技と音声 · 言葉より先に、表情が変わる

2 人が 2 つのドアを開けます。人物も声も生成されたものです。セリフ、口の動き、ドアのきしむ音まで、1 回のレンダリングから生まれています。

[![女性、続いて男性がドアを開け、光る荷物を持った配達員を迎える](../media/doors.webp)](https://cuddler.ai/brand/blog/seedance26-two-doors-5bccd395e2.mp4)

[▶ 再生](https://cuddler.ai/brand/blog/seedance26-two-doors-5bccd395e2.mp4)

- **スペイン語** · ¡Por fin! Gracias. · 「やっと来た！ありがとう。」<br>ドアの隙間では警戒した顔。荷物に目を落とし、それから笑顔になる。
- **日本語** · 間に合った。ありがとう。<br>荷物を見て、一瞬目を閉じ、息をついてから話しだす。

ByteDance が挙げる対応言語は 11。印がついたふたつが、このクリップで話されている言語です。

中国語 · 英語 · **スペイン語** · インドネシア語 · マレー語 · タイ語 · アラビア語 · ポルトガル語 · ベトナム語 · **日本語** · 韓国語

## 参照素材 · 12 枚の画像に、役割を 1 つずつ

プロンプトでは画像を 1 枚ずつ一度だけ挙げ、何のための画像かを書いています。

[![雪の山道で、配達員が石造りの小屋の前を走り抜ける](../media/pass.webp)](https://cuddler.ai/brand/model-showcase/seedance26-mountain-pass-d8a647c2c6.mp4)

[▶ 再生](https://cuddler.ai/brand/model-showcase/seedance26-mountain-pass-d8a647c2c6.mp4)

| ![](../media/ref-01.webp) | ![](../media/ref-02.webp) | ![](../media/ref-03.webp) | ![](../media/ref-04.webp) |
| --- | --- | --- | --- |
| 1. ヘルメット、正面 | 2. ヘルメット、横 | 3. ジャケット | 4. グローブ |

| ![](../media/ref-05.webp) | ![](../media/ref-06.webp) | ![](../media/ref-07.webp) | ![](../media/ref-08.webp) |
| --- | --- | --- | --- |
| 5. バイク、横 | 6. バイク、後ろ | 7. 光る荷物 | 8. 山並み |

| ![](../media/ref-09.webp) | ![](../media/ref-10.webp) | ![](../media/ref-11.webp) | ![](../media/ref-12.webp) |
| --- | --- | --- | --- |
| 9. 道とガードレール | 10. カーブの石小屋 | 11. 空 | 12. 色だけ |

1 本のクリップに、画像 30 枚、動画 10 本、音声 10 本まで。このクリップでは、印のついた 12 枚を使いました。

## 解像度と料金 · 720p で試し、決まったら本番

720p と 1080p は Studio、Cuddler MCP、Cuddler API で、4K は API だけで使えます。

| 画面 | Studio のプラン | Studio で 5 秒のクレジット | API の 1 秒あたりの料金 |
| --- | --- | --- | --- |
| **720p** (1280 × 720) | Pro は最長 15 秒、Ultra は最長 30 秒 | 165 | 約 $0.379 |
| **1080p** (1920 × 1080) | Ultra で最長 30 秒 | 405 | 約 $0.933 |
| **4K** (3840 × 2160) | Studio では非対応 | Studio では非対応 | 約 $1.516 |

API の料金は 16:9、参照動画なしの場合です。参照動画を加えると、Studio でも API でも料金が上がります。料金は 2026年12月25日 時点のものです。最新の料金は「[クリップ、プラン、クレジット](https://cuddler.ai/models/seedance-2-6)」で確認できます。

## プロンプト · 4 つの部分を、いつもこの順で

上のトンネルのショットに使ったプロンプトの全文です。順番はそのまま、物語だけ入れ替えて、タイムコードは書かないでください。

1. **画面** · 長さ、アスペクト比、質感を 1 行で。
2. **誰が、何を** · 人物、服装、持っている物。
3. **起こること** · 1 文に動きは 1 つ、起こる順に。
4. **音声、そして制限** · 聞かせたいものを先に、見せたくないものを後に。

```text
6 seconds, 16:9. Photoreal, cinematic, 35mm film look, one continuous shot.

One adult courier: a full-face helmet whose mirrored visor hides the face completely, a mustard-yellow riding jacket, a softly glowing amber parcel strapped to the back, a matte-black motorcycle with no branding.

Chase low behind the rear wheel through a long tunnel, close enough to see water lift off the tyre while the ceiling lights streak past. Rise over the rider's shoulder as the tunnel mouth grows, until the road ahead fills the frame. Open onto the sea: the walls fall away, the bridge cables fan out, gulls scatter from the rail and a golden haze lies on the water at sunrise.

The engine is hard and close inside the tunnel, then lets go into wind, waves and gulls. No music, no text, no subtitles, no logos, no licence plates.
```

## モデルの選び方 · 別のモデルが向いているとき

Seedance 2.6 は、残す 1 本のためのモデルです。その前の段階なら、次のモデルのほうが安く済みます。

- 480p で手早く下書き · [Seedance 2.5 Flash](https://cuddler.ai/models/seedance-2-5-flash)
- 480p のプレビューを、同じクリップのまま 1080p に · [Seedance 2.5](https://cuddler.ai/models/seedance-2-5)

## 自分のシーンで試す

Studio で Seedance 2.6 を使うには Pro または Ultra が必要です。「生成する」を押す前に、料金が表示されます。

[Studio で開く](https://cuddler.ai/studio/prompt/new?modelId=seedance-2.6) · [API を使う](https://platform.cuddler.ai/docs/videos) · [ガイドを読む](https://cuddler.ai/docs/seedance-2-6-guide) · [公開記事を読む](https://cuddler.ai/blog/seedance-2-6-on-cuddler) · [クリップ、プラン、クレジット](https://cuddler.ai/models/seedance-2-6)
