[English](en.md) · **简体中文** · [繁體中文](zh-Hant.md) · [日本語](ja.md) · [한국어](ko.md) · [Español](es.md) · [Français](fr.md) · [Deutsch](de.md) · [Português](pt.md) · [العربية](ar.md) · [Русский](ru.md) · [हिन्दी](hi.md)

[HTML](../html/zh.html)

# Seedance 2.6 · 三十秒，一镜到底

**字节跳动的视频模型**

一个信使，一个发光的包裹，一条文字 prompt。这 30 秒是 Seedance 2.6 连同声音一次生成的，没有剪辑，也没有拼接。

[在 Studio 打开](https://cuddler.ai/studio/prompt/new?modelId=seedance-2.6) · [用 API 调用](https://platform.cuddler.ai/docs/videos)

[![一段 30 秒的长镜头：信使从车库坡道骑出，穿过夜市，一直到灯塔下](../media/take.webp)](https://cuddler.ai/brand/blog/seedance26-thirty-second-take-1b48123b55.mp4)

[▶ 播放](https://cuddler.ai/brand/blog/seedance26-thirty-second-take-1b48123b55.mp4)

- 0:00 **车库坡道** · 正对骑手，一路后退
- 0:04 **夜市** · 退着穿过摊位
- 0:08 **还在夜市** · 拉远，车灯露出来
- 0:13 **海堤** · 让骑手先过，绕到身后
- 0:20 **灯塔** · 车停下，镜头滑到侧面
- 0:25 **整条来路** · 包裹举起，镜头退远

| 单条时长 | 分辨率 | 参考素材 | 声音 |
| --- | --- | --- | --- |
| 4 到 30 秒 | 720p、1080p，API 另有 4K | 30 张图、10 段视频、10 条音频 | 和画面一次生成 |

## 听懂调度 · 三句调度，按顺序走完

每句话只给镜头一个任务。

[![骑摩托的信使冲出隧道，上了跨海大桥](../media/tunnel.webp)](https://cuddler.ai/brand/model-showcase/seedance26-tunnel-bridge-5b567d9e5b.mp4)

[▶ 播放](https://cuddler.ai/brand/model-showcase/seedance26-tunnel-bridge-5b567d9e5b.mp4)

1. Chase low behind the rear wheel through a long tunnel, close enough to see water lift off the tyre while the ceiling lights streak past.<br>贴着后轮低低地追，穿过长隧道，近到能看见轮胎带起的水，顶灯一道道划过。
2. Rise over the rider's shoulder as the tunnel mouth grows, until the road ahead fills the frame.<br>隧道口越来越大，镜头升过骑手肩膀，直到前方的路占满画面。
3. Open onto the sea: the walls fall away, the bridge cables fan out, gulls scatter from the rail and a golden haze lies on the water at sunrise.<br>眼前打开是海：墙退开，桥索展开，海鸥从栏杆上散开，日出的金色雾气铺在水面上。

## 动作 · 动作有前因后果

这条 prompt 没写「动感」这类词，只写每件事为什么发生：带子断了，所以包裹滑落，所以骑手伸手去够。

[![信使骑车飞越两座湿漉漉的屋顶，半空接住滑落的包裹](../media/jump.webp)](https://cuddler.ai/brand/model-showcase/seedance26-roof-jump-3f13f10402.mp4)

[▶ 播放](https://cuddler.ai/brand/model-showcase/seedance26-roof-jump-3f13f10402.mp4)

| ![](../media/jump-1.webp) | ![](../media/jump-2.webp) | ![](../media/jump-3.webp) | ![](../media/jump-4.webp) | ![](../media/jump-5.webp) |
| --- | --- | --- | --- | --- |
| 1. 轮胎咬住地面，车冲出屋顶边缘 | 2. 带子断开，包裹滑落 | 3. 一只手扶车，另一只手接住 | 4. 两轮落在对面屋顶 | 5. 积水从轮下炸开 |

## 表演和声音 · 神情先变，话才出口

两个人打开两扇门。人是生成的，声音也是：台词、口型、门轴的吱呀声都出自同一次生成。

[![一位女士和一位男士先后开门，信使递上发光的包裹](../media/doors.webp)](https://cuddler.ai/brand/blog/seedance26-two-doors-5bccd395e2.mp4)

[▶ 播放](https://cuddler.ai/brand/blog/seedance26-two-doors-5bccd395e2.mp4)

- **西班牙语** · ¡Por fin! Gracias. · 「终于到了！谢谢。」<br>门缝里先是戒备，目光落到包裹上，笑意才出来。
- **日语** · 間に合った。ありがとう。 · 「赶上了。谢谢你。」<br>看见包裹，先闭了一下眼，松口气，才开口。

字节跳动列出 11 种可说的语言，亮起的两种出自这段片子。

中文 · 英语 · **西班牙语** · 印度尼西亚语 · 马来语 · 泰语 · 阿拉伯语 · 葡萄牙语 · 越南语 · **日语** · 韩语

## 参考素材 · 十二张图，各管一件事

prompt 里每张图只点名一次，写清它管什么。

[![信使在雪山公路上骑过一座石屋](../media/pass.webp)](https://cuddler.ai/brand/model-showcase/seedance26-mountain-pass-d8a647c2c6.mp4)

[▶ 播放](https://cuddler.ai/brand/model-showcase/seedance26-mountain-pass-d8a647c2c6.mp4)

| ![](../media/ref-01.webp) | ![](../media/ref-02.webp) | ![](../media/ref-03.webp) | ![](../media/ref-04.webp) |
| --- | --- | --- | --- |
| 1. 头盔，正面 | 2. 头盔，侧面 | 3. 夹克 | 4. 手套 |

| ![](../media/ref-05.webp) | ![](../media/ref-06.webp) | ![](../media/ref-07.webp) | ![](../media/ref-08.webp) |
| --- | --- | --- | --- |
| 5. 摩托车，侧面 | 6. 摩托车，后面 | 7. 发光的包裹 | 8. 山 |

| ![](../media/ref-09.webp) | ![](../media/ref-10.webp) | ![](../media/ref-11.webp) | ![](../media/ref-12.webp) |
| --- | --- | --- | --- |
| 9. 公路和护栏 | 10. 弯道上的石屋 | 11. 天空 | 12. 只管颜色 |

一条片子最多放 30 张图、10 段视频、10 条音频。这条用了亮起的 12 张。

## 分辨率和价格 · 先用 720p 试，定了再出大图

720p 和 1080p 在 Studio、Cuddler MCP 和 Cuddler API 都能用，4K 只在 API。

| 画面 | Studio 套餐 | Studio 5 秒所需积分 | API 每秒价格 |
| --- | --- | --- | --- |
| **720p** (1280 × 720) | Pro 最长 15 秒，Ultra 最长 30 秒 | 165 | 约 $0.379 |
| **1080p** (1920 × 1080) | Ultra 最长 30 秒 | 405 | 约 $0.933 |
| **4K** (3840 × 2160) | Studio 不提供 | Studio 不提供 | 约 $1.516 |

API 价按 16:9、不带参考视频计算。加参考视频，Studio 和 API 都会加价。价格核对于 2026年12月24日，最新价格见「[更多片段、套餐和积分](https://cuddler.ai/models/seedance-2-6)」。

## Prompt · 四段，顺序固定

这就是上面隧道那条的完整 prompt。顺序照搬，故事换成你的，不要写秒数。

1. **画面规格** · 时长、画幅、质感，一行写完。
2. **人和物** · 人、衣服、手里的东西。
3. **发生什么** · 一句一个动作，按发生的先后写。
4. **声音，再写不要什么** · 先写想听到什么，再写不想看到什么。

```text
6 seconds, 16:9. Photoreal, cinematic, 35mm film look, one continuous shot.

One adult courier: a full-face helmet whose mirrored visor hides the face completely, a mustard-yellow riding jacket, a softly glowing amber parcel strapped to the back, a matte-black motorcycle with no branding.

Chase low behind the rear wheel through a long tunnel, close enough to see water lift off the tyre while the ceiling lights streak past. Rise over the rider's shoulder as the tunnel mouth grows, until the road ahead fills the frame. Open onto the sea: the walls fall away, the bridge cables fan out, gulls scatter from the rail and a golden haze lies on the water at sunrise.

The engine is hard and close inside the tunnel, then lets go into wind, waves and gulls. No music, no text, no subtitles, no logos, no licence plates.
```

## 选哪个模型 · 什么时候该用别的

Seedance 2.6 适合出最后留下的那一版。之前的步骤，用下面这些更省。

- 先出一条 480p 草稿 · [Seedance 2.5 Flash](https://cuddler.ai/models/seedance-2-5-flash)
- 先看 480p 预览，再把同一条出成 1080p · [Seedance 2.5](https://cuddler.ai/models/seedance-2-5)

## 用你自己的场景试一条

在 Studio 用 Seedance 2.6 需要 Pro 或 Ultra。按下生成之前，Studio 会先显示价格。

[在 Studio 打开](https://cuddler.ai/studio/prompt/new?modelId=seedance-2.6) · [用 API 调用](https://platform.cuddler.ai/docs/videos) · [看使用指南](https://cuddler.ai/docs/seedance-2-6-guide) · [看发布文章](https://cuddler.ai/blog/seedance-2-6-on-cuddler) · [更多片段、套餐和积分](https://cuddler.ai/models/seedance-2-6)
