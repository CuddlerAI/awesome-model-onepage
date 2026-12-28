[English](en.md) · **简体中文** · [繁體中文](zh-Hant.md) · [日本語](ja.md) · [한국어](ko.md) · [Español](es.md) · [Français](fr.md) · [Deutsch](de.md) · [Português](pt.md) · [العربية](ar.md) · [Русский](ru.md) · [हिन्दी](hi.md)

[HTML](../html/zh.html)

# MAGI-2

**三十秒，没人喊停。**

MAGI-2 一镜 4 到 30 秒，1080p。人说话、现场声和画面，一次生成。

[在 Studio 打开](https://cuddler.ai/studio?agent=idea&model=magi-2) · [用 API 调用](https://platform.cuddler.ai/docs/videos) · [模型页](https://cuddler.ai/models/magi-2)

[![一个镜头里，穿黄雨衣的女人走进夜市，接过一碗面，吃一口，对着镜头说话](../media/walk-poster.webp)](https://cuddler.ai/lab/one-page-media/magi-2/walk.mp4)

[▶ 播放](https://cuddler.ai/lab/one-page-media/magi-2/walk.mp4)

MAGI-2 做的一条 30 秒，一镜到底，声音是它自己的。打开声音，第 10 秒有人说话。

| 一镜时长 | 尺寸 | 从什么开始 | 声音 |
| --- | --- | --- | --- |
| **4 到 30 秒** | **1080p，六种画幅** | **文字、首帧，或首尾帧** | **台词、音效、音乐一起生成** |

## prompt 写了四段，片子就走了四段。

prompt 给每几秒都安排了事。片子按顺序走，第一口面和最后一句台词，都落在差不多的时间上。

[![一个镜头里，穿黄雨衣的女人走进夜市，接过一碗面，吃一口，对着镜头说话](../media/walk-poster.webp)](https://cuddler.ai/lab/one-page-media/magi-2/walk.mp4)

[▶ 播放](https://cuddler.ai/lab/one-page-media/magi-2/walk.mp4)

- `0:00` *The camera follows close behind a young woman in a yellow raincoat as she walks into the market* prompt 写的是 0:00 起。
- `0:07` *The cook slides a bowl across the counter* 写的是 0:06 起，他在 0:10 开口。
- `0:14` *The camera arcs around to her face as she takes the first bite* 写的是 0:14 起，还是这一个镜头，已经绕到正面。
- `0:21` *She turns, looks straight into the lens, lifts the bowl a little* 写的是 0:22 起。“You should try this.”
- `0:26` *The camera slowly pulls back and rises to show the whole glowing street* 升起来，越过摊位的棚顶。

## 台词写进引号，就有人说出来。

斗牛犬本来是一张图，女孩是只凭文字写出来的。

[![穿灰西装的斗牛犬在餐桌上对戴厨师帽的小熊说话](../media/dinner-poster.webp)](https://cuddler.ai/lab/one-page-media/magi-2/dinner.mp4)

[▶ 播放](https://cuddler.ai/lab/one-page-media/magi-2/dinner.mp4)

- `0:01` 英语：**My compliments to the chef.** 替我夸夸厨师。 prompt 要的是 “a deep, dry voice”，低沉又一本正经。他先把嘴里的嚼完。

[![动画风格，银发、围红围巾的女孩在站台上转身说话](../media/platform-poster.webp)](https://cuddler.ai/lab/one-page-media/magi-2/platform.mp4)

[▶ 播放](https://cuddler.ai/lab/one-page-media/magi-2/platform.mp4)

- `0:04` 英语：**You’re late. I saved you a seat.** 你迟到了。我给你留了座位。 手绘动画风格，竖屏，10 秒。列车开过，她转身，说完门才开。

## 这是街，这是表，你走过去。

两张毫无关系的图，给它五秒接起来。镜头自己推到窗前，中间穿过去的那一下是一段柔和的叠化。

| ![雨后石板路上，青绿色的店面和一辆红色自行车](https://platform.cuddler.ai/explore/showcases-2026-10-16/vidu-q4-preview-9125f6f534/input.jpg) | ![打开的金色怀表，里面有座小小的天文台](https://platform.cuddler.ai/explore/showcases-2026-10-17/runway-gen4-turbo-4f160be619/input.jpg) |
| --- | --- |
| 首帧 | 尾帧 |

[![画面从雨后的街道穿过橱窗，到桌上的一块怀表](../media/window-poster.webp)](https://cuddler.ai/lab/one-page-media/magi-2/window.mp4)

[▶ 播放](https://cuddler.ai/lab/one-page-media/magi-2/window.mp4)

做出来的片子，雨声慢慢变成了滴答声。

## 按秒算，最长三十秒。

只有 1080p 一种尺寸，价格只跟着时长走。

|  | 4 秒 | 5 秒 | 10 秒 | 15 秒 | 20 秒 | 25 秒 | 30 秒 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| **1080p** | 44 积分 | 55 积分 | 110 积分 | 165 积分 | 220 积分 | 275 积分 | 330 积分 |

积分是 Studio 里一条的价格，含声音。 Pro 最长 15 秒，再长要 Ultra。

| 尺寸 | 套餐 | Studio，5 秒一条 | API，每秒 |
| --- | --- | --- | --- |
| 1080p | Pro、Ultra | 55 积分 | $0.12 |

Studio 按积分计价；API 是美元标准价。

`21:9` `16:9` `4:3` `1:1` `3:4` `9:16`

六种都是 1080p。

价格核对于 2026年12月28日，最新价格见「[模型页](https://cuddler.ai/models/magi-2)」。

## 像写通告单一样写。

30 秒那条的完整 prompt：先立规矩，再分四段时间，最后写声音。

- **规矩和地点** *One continuous 30-second shot, single take, no cuts. A night market street just after rain, neon signs reflected in puddles, photorealistic.*
- **走进去** *0:00-0:06 - The camera follows close behind a young woman in a yellow raincoat as she walks into the market; steam rises from food stalls on both sides.*
- **说话** *0:06-0:14 - She stops at a noodle stall. The cook slides a bowl across the counter and says: "Extra spicy, like always." She laughs and answers: "You remember."*
- **尝一口** *0:14-0:22 - The camera arcs around to her face as she takes the first bite and her eyes widen; a paper lantern sways above her.*
- **对着镜头说，然后离开** *0:22-0:30 - She turns, looks straight into the lens, lifts the bowl a little and says: "You should try this." The camera slowly pulls back and rises to show the whole glowing street.*
- **听到什么** *Sound: sizzling woks, crowd murmur, water dripping from awnings, their voices, soft distant music.*

```text
One continuous 30-second shot, single take, no cuts. A night market street just after rain, neon signs reflected in puddles, photorealistic.
0:00-0:06 - The camera follows close behind a young woman in a yellow raincoat as she walks into the market; steam rises from food stalls on both sides.
0:06-0:14 - She stops at a noodle stall. The cook slides a bowl across the counter and says: "Extra spicy, like always." She laughs and answers: "You remember."
0:14-0:22 - The camera arcs around to her face as she takes the first bite and her eyes widen; a paper lantern sways above her.
0:22-0:30 - She turns, looks straight into the lens, lifts the bowl a little and says: "You should try this." The camera slowly pulls back and rises to show the whole glowing street.
Sound: sizzling woks, crowd murmur, water dripping from awnings, their voices, soft distant music.
```

## 什么时候换别的。

MAGI-2 适合一个长镜头，里面有人说话。

- 要用一组参考图固定人或产品：[Seedance 2.6](https://cuddler.ai/models/seedance-2-6)
- 先出小尺寸的快速草稿：[Kling 4.0 Flash](https://cuddler.ai/models/kling-4-0-flash)
- 15 秒以内，Plus 套餐就想用：[Seedance 2.0](https://cuddler.ai/models/seedance-2-0)

## 给你三十秒，谁先开口？

打开 Studio 就选好了 MAGI-2，生成之前先看到价格。

[在 Studio 打开](https://cuddler.ai/studio?agent=idea&model=magi-2) · [用 API 调用](https://platform.cuddler.ai/docs/videos) · [模型页](https://cuddler.ai/models/magi-2)
