[English](en.md) · [简体中文](zh.md) · **繁體中文** · [日本語](ja.md) · [한국어](ko.md) · [Español](es.md) · [Français](fr.md) · [Deutsch](de.md) · [Português](pt.md) · [العربية](ar.md) · [Русский](ru.md) · [हिन्दी](hi.md)

[HTML](../html/zh-Hant.html)

# Seedance 2.6 · 三十秒，一鏡到底

**字節跳動的影片模型**

一個信使，一個發光的包裹，一條文字 prompt。這 30 秒是 Seedance 2.6 連同聲音一次生成的，沒有剪輯，也沒有拼接。

[在 Studio 開啟](https://cuddler.ai/studio/prompt/new?modelId=seedance-2.6) · [用 API 呼叫](https://platform.cuddler.ai/docs/videos)

[![一段 30 秒的長鏡頭：信使從車庫坡道騎出，穿過夜市，一直到燈塔下](../media/take.webp)](https://cuddler.ai/brand/blog/seedance26-thirty-second-take-1b48123b55.mp4)

[▶ 播放](https://cuddler.ai/brand/blog/seedance26-thirty-second-take-1b48123b55.mp4)

- 0:00 **車庫坡道** · 正對騎手，一路後退
- 0:04 **夜市** · 退著穿過攤位
- 0:08 **還在夜市** · 拉遠，車燈露出來
- 0:13 **海堤** · 讓騎手先過，繞到身後
- 0:20 **燈塔** · 車停下，鏡頭滑到側面
- 0:25 **整條來路** · 包裹舉起，鏡頭退遠

| 單條時長 | 解析度 | 參考素材 | 聲音 |
| --- | --- | --- | --- |
| 4 到 30 秒 | 720p、1080p，API 另有 4K | 30 張圖、10 段影片、10 條音訊 | 和畫面一次生成 |

## 聽懂調度 · 三句調度，按順序走完

每句話只給鏡頭一個任務。

[![騎摩托的信使衝出隧道，上了跨海大橋](../media/tunnel.webp)](https://cuddler.ai/brand/model-showcase/seedance26-tunnel-bridge-5b567d9e5b.mp4)

[▶ 播放](https://cuddler.ai/brand/model-showcase/seedance26-tunnel-bridge-5b567d9e5b.mp4)

1. Chase low behind the rear wheel through a long tunnel, close enough to see water lift off the tyre while the ceiling lights streak past.<br>貼著後輪低低地追，穿過長隧道，近到能看見輪胎帶起的水，頂燈一道道劃過。
2. Rise over the rider's shoulder as the tunnel mouth grows, until the road ahead fills the frame.<br>隧道口越來越大，鏡頭升過騎手肩膀，直到前方的路佔滿畫面。
3. Open onto the sea: the walls fall away, the bridge cables fan out, gulls scatter from the rail and a golden haze lies on the water at sunrise.<br>眼前展開是海：牆退開，橋索展開，海鷗從欄杆上散開，日出的金色霧氣鋪在水面上。

## 動作 · 動作有前因後果

這條 prompt 沒寫「動感」這類詞，只寫每件事為什麼發生：帶子斷了，所以包裹滑落，所以騎手伸手去抓。

[![信使騎車飛越兩座濕漉漉的屋頂，半空接住滑落的包裹](../media/jump.webp)](https://cuddler.ai/brand/model-showcase/seedance26-roof-jump-3f13f10402.mp4)

[▶ 播放](https://cuddler.ai/brand/model-showcase/seedance26-roof-jump-3f13f10402.mp4)

| ![](../media/jump-1.webp) | ![](../media/jump-2.webp) | ![](../media/jump-3.webp) | ![](../media/jump-4.webp) | ![](../media/jump-5.webp) |
| --- | --- | --- | --- | --- |
| 1. 輪胎咬住地面，車衝出屋頂邊緣 | 2. 帶子斷開，包裹滑落 | 3. 一隻手扶車，另一隻手接住 | 4. 兩輪落在對面屋頂 | 5. 積水從輪下炸開 |

## 表演和聲音 · 神情先變，話才出口

兩個人打開兩扇門。人是生成的，聲音也是：台詞、口型、門軸的吱呀聲都出自同一次生成。

[![一位女士和一位男士先後開門，信使遞上發光的包裹](../media/doors.webp)](https://cuddler.ai/brand/blog/seedance26-two-doors-5bccd395e2.mp4)

[▶ 播放](https://cuddler.ai/brand/blog/seedance26-two-doors-5bccd395e2.mp4)

- **西班牙文** · ¡Por fin! Gracias. · 「終於到了！謝謝。」<br>門縫裡先是戒備，目光落到包裹上，笑意才出來。
- **日文** · 間に合った。ありがとう。 · 「趕上了。謝謝你。」<br>看見包裹，先閉了一下眼，鬆口氣，才開口。

字節跳動列出 11 種可說的語言，亮起的兩種出自這段片子。

中文 · 英文 · **西班牙文** · 印尼文 · 馬來文 · 泰文 · 阿拉伯文 · 葡萄牙文 · 越南文 · **日文** · 韓文

## 參考素材 · 十二張圖，各管一件事

prompt 裡每張圖只點名一次，寫清它管什麼。

[![信使在雪山公路上騎過一座石屋](../media/pass.webp)](https://cuddler.ai/brand/model-showcase/seedance26-mountain-pass-d8a647c2c6.mp4)

[▶ 播放](https://cuddler.ai/brand/model-showcase/seedance26-mountain-pass-d8a647c2c6.mp4)

| ![](../media/ref-01.webp) | ![](../media/ref-02.webp) | ![](../media/ref-03.webp) | ![](../media/ref-04.webp) |
| --- | --- | --- | --- |
| 1. 頭盔，正面 | 2. 頭盔，側面 | 3. 夾克 | 4. 手套 |

| ![](../media/ref-05.webp) | ![](../media/ref-06.webp) | ![](../media/ref-07.webp) | ![](../media/ref-08.webp) |
| --- | --- | --- | --- |
| 5. 摩托車，側面 | 6. 摩托車，後面 | 7. 發光的包裹 | 8. 山 |

| ![](../media/ref-09.webp) | ![](../media/ref-10.webp) | ![](../media/ref-11.webp) | ![](../media/ref-12.webp) |
| --- | --- | --- | --- |
| 9. 公路和護欄 | 10. 彎道上的石屋 | 11. 天空 | 12. 只管顏色 |

一條片子最多放 30 張圖、10 段影片、10 條音訊。這條用了亮起的 12 張。

## 解析度和價格 · 先用 720p 試，定了再出大圖

720p 和 1080p 在 Studio、Cuddler MCP 和 Cuddler API 都能用，4K 只在 API。

| 畫面 | Studio 套餐 | Studio 5 秒所需積分 | API 每秒價格 |
| --- | --- | --- | --- |
| **720p** (1280 × 720) | Pro 最長 15 秒，Ultra 最長 30 秒 | 165 | 約 $0.379 |
| **1080p** (1920 × 1080) | Ultra 最長 30 秒 | 405 | 約 $0.933 |
| **4K** (3840 × 2160) | Studio 不提供 | Studio 不提供 | 約 $1.516 |

API 價按 16:9、不帶參考影片計算。加參考影片，Studio 和 API 都會加價。價格核對於 2026年12月24日，最新價格見「[更多片段、套餐和積分](https://cuddler.ai/models/seedance-2-6)」。

## Prompt · 四段，順序固定

這就是上面隧道那條的完整 prompt。順序照搬，故事換成你的，不要寫秒數。

1. **畫面規格** · 時長、畫幅、質感，一行寫完。
2. **人和物** · 人、衣服、手裡的東西。
3. **發生什麼** · 一句一個動作，按發生的先後寫。
4. **聲音，再寫不要什麼** · 先寫想聽到什麼，再寫不想看到什麼。

```text
6 seconds, 16:9. Photoreal, cinematic, 35mm film look, one continuous shot.

One adult courier: a full-face helmet whose mirrored visor hides the face completely, a mustard-yellow riding jacket, a softly glowing amber parcel strapped to the back, a matte-black motorcycle with no branding.

Chase low behind the rear wheel through a long tunnel, close enough to see water lift off the tyre while the ceiling lights streak past. Rise over the rider's shoulder as the tunnel mouth grows, until the road ahead fills the frame. Open onto the sea: the walls fall away, the bridge cables fan out, gulls scatter from the rail and a golden haze lies on the water at sunrise.

The engine is hard and close inside the tunnel, then lets go into wind, waves and gulls. No music, no text, no subtitles, no logos, no licence plates.
```

## 選哪個模型 · 什麼時候該用別的

Seedance 2.6 適合出最後留下的那一版。之前的步驟，用下面這些更省。

- 先出一條 480p 草稿 · [Seedance 2.5 Flash](https://cuddler.ai/models/seedance-2-5-flash)
- 先看 480p 預覽，再把同一條出成 1080p · [Seedance 2.5](https://cuddler.ai/models/seedance-2-5)

## 用你自己的場景試一條

在 Studio 用 Seedance 2.6 需要 Pro 或 Ultra。按下生成之前，Studio 會先顯示價格。

[在 Studio 開啟](https://cuddler.ai/studio/prompt/new?modelId=seedance-2.6) · [用 API 呼叫](https://platform.cuddler.ai/docs/videos) · [看使用指南](https://cuddler.ai/docs/seedance-2-6-guide) · [看發布文章](https://cuddler.ai/blog/seedance-2-6-on-cuddler) · [更多片段、套餐和積分](https://cuddler.ai/models/seedance-2-6)
