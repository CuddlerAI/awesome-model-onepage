[English](en.md) · [简体中文](zh.md) · **繁體中文** · [日本語](ja.md) · [한국어](ko.md) · [Español](es.md) · [Français](fr.md) · [Deutsch](de.md) · [Português](pt.md) · [العربية](ar.md) · [Русский](ru.md) · [हिन्दी](hi.md)

[HTML](../html/zh-Hant.html)

# Seedream 5.5

**只改一處，整條街不動。**

Seedream 5.5 出圖、改圖都是 2K。說清楚改什麼、留什麼，然後接著往下做。

[在 Studio 開啟](https://cuddler.ai/studio?tab=image&imageModel=seedream-5.5) · [用 API 呼叫](https://platform.cuddler.ai/docs/images) · [模型頁](https://cuddler.ai/models/seedream-5-5)

![穿駝色大衣的人走過公園圍欄，圍巾是芥末黃](https://asset.cuddler.ai/lab/ad-library/v1/57e53a121684d900ae393d02f88e0d3f058fd16840dd2d1535ee839f4a0acf99.jpg)

![同一條街同一步，大衣是炭灰色，圍巾是紅色](https://asset.cuddler.ai/lab/ad-library/v1/5766f223967dd4ab192073d9d88983ff2868cbdfeb65b99e3026bff12e430ee3.jpg)

![同一條街同一步，身側多了一個棕色的包](https://asset.cuddler.ai/lab/ad-library/v1/de55b9cd62fd391ec08d358e13d0ec59eeedf2aba26f67dd2a57cbbe1e51e761.jpg)

同一張原圖改了三次：圍巾、大衣、加一個包。都是 Cuddler 用 Seedream 5.5 做的。

| Studio 尺寸 | 參考圖 | 背景 | 套餐 |
| --- | --- | --- | --- |
| **2K** | **最多 9 張** | **正常或透明 PNG** | **Pro 和 Ultra** |

## 先說改什麼，再說留什麼

prompt 只要求換沙發，茶几、落地燈和地上的光都寫在「保留」裡。

| 原圖 | 改後 |
| --- | --- |
| ![淺色客廳，灰色沙發](../media/sofa-before.webp) | ![同一個客廳，沙發換成深綠絲絨](../media/sofa-after.webp) |

- **只改這一處** *Change only the sofa fabric to dark green velvet, keeping the sofa's shape and size.*
- **要保留的** *Keep the room layout, the coffee table and vase, the floor lamp, the rug, the walls and the daylight exactly as in image 1.*
- **畫面本身** *Keep the framing, the camera angle, the lighting and every detail not named above exactly as in image 1.*

```text
Use image 1 as the picture to edit. Change only the sofa fabric to dark green velvet, keeping the sofa's shape and size. Keep the room layout, the coffee table and vase, the floor lamp, the rug, the walls and the daylight exactly as in image 1. Keep the framing, the camera angle, the lighting and every detail not named above exactly as in image 1. No text, no logos, no watermark.
```

## 紅鞋帶，一隻可頌，一面暖色的牆

下面每張都從一張成圖開始，只寫要改的那一處。

**白鞋帶換成紅的**

![圓台上的白球鞋，鞋帶是紅的](https://asset.cuddler.ai/lab/ad-library/v1/63d4645a2b9245769cbe01442b68ebaaea591359c32897fba9ce7514210ac651.jpg)

> Use image 1 as the picture to edit. Change only the laces: make them bright red. Keep the rest of the sneaker, the plinth, the cobalt-blue background, the light and the shadow exactly as in image 1. Keep the framing, the camera angle, the lighting and every detail not named above exactly as in image 1. No text, no logos, no watermark.

**咖啡旁邊加一隻可頌**

![大理石桌上的拿鐵，旁邊一隻可頌](https://asset.cuddler.ai/lab/ad-library/v1/de5128a8752c27bcd89143f2be4449ce7d505baf6cc34634d7807e69a13b807f.jpg)

> Use image 1 as the picture to edit. Add one thing only: a golden croissant on a small plain white plate on the table to the right of the cup. Keep the cup, the saucer, the latte art, the spoon, the marble table and the blurred café behind exactly as in image 1. Keep the framing, the camera angle, the lighting and every detail not named above exactly as in image 1. No text, no logos, no watermark.

**白牆刷成陶土色**

![陶土色牆前的灰沙發](https://asset.cuddler.ai/lab/ad-library/v1/0131ebac1b2fd28c243f59595320a6208d2514cec5777a7191468dafe483c37d.jpg)

> Use image 1 as the picture to edit. Change only the colour of the wall behind the sofa to a warm terracotta. Keep the sofa, the coffee table and vase, the floor lamp, the rug, the window and the daylight exactly as in image 1. Keep the framing, the camera angle, the lighting and every detail not named above exactly as in image 1. No text, no logos, no watermark.

**紙燈換成黃銅落地燈**

![灰沙發上方的黃銅弧形燈](https://asset.cuddler.ai/lab/ad-library/v1/b140791f1aaa879f3adcc72859a535458c938876473bab3502075205142198c6.jpg)

> Use image 1 as the picture to edit. Replace only the white paper floor lamp with a tall brushed-brass arc floor lamp standing in the same spot. Keep the sofa, the coffee table and vase, the rug, the walls, the window and the daylight exactly as in image 1. Keep the framing, the camera angle, the lighting and every detail not named above exactly as in image 1. No text, no logos, no watermark.

**大理石桌換成胡桃木**

![深色胡桃木桌上的拿鐵](https://asset.cuddler.ai/lab/ad-library/v1/273248bdda14d54869d5adcf543602d0d4368592c6c3c34d367f3d36056b238e.jpg)

> Use image 1 as the picture to edit. Change only the table top from white marble to dark walnut wood. Keep the cup, the saucer, the latte art, the spoon, the light and the blurred café behind exactly as in image 1. Keep the framing, the camera angle, the lighting and every detail not named above exactly as in image 1. No text, no logos, no watermark.

## 一件東西、一個地方、一種畫風

三張參考圖各管一件事：花瓶保住形狀，窗台帶來雨夜，那幅梨只借筆觸。

| ![白底上的灰綠色花瓶](../media/vase.webp) | ![雨夜的窗台，窗外是城市燈光](../media/window.webp) | ![水粉畫：兩隻梨和一個水壺](../media/pears.webp) |
| --- | --- | --- |
| 產品 | 地方 | 畫風 |

![水粉畫風，花瓶放在雨夜窗台上](https://asset.cuddler.ai/lab/ad-library/v1/771c3035938c2b650e4028f95adcc1d1da5172a67d279a03f4f676a06107eb10.jpg)

出來的圖：花瓶放在那個窗台上，用的是那種顏料的質感。

**包放在沙丘上，暖調畫報光**

![沙丘間的石頭上放著棕色皮包](https://asset.cuddler.ai/lab/ad-library/v1/7739e1d02f7cd152b91912adb90de93b24ec7ee5826155c309f21177c6748827.jpg)

> Image 1 is the product: keep its shape, colour, material and details exactly. Image 2 is the setting: place the product naturally in this place. Image 3 is the style reference: render the whole picture in its look (its colour palette, its light and its medium, for example paint or black-and-white film), but do not copy its objects. One finished advertising picture; the product is the large, clear hero in the centre, filling about a third of the frame. No text, no lettering, no logos, no watermark anywhere in the picture.

**同一個包，放在雨夜窗邊**

![夜裡溼漉漉的窗台上的皮包](https://asset.cuddler.ai/lab/ad-library/v1/c19762d4d936c034dc52cf64c1588a247dc001e43698d3537af972b1fbf4d3ef.jpg)

> Image 1 is the product: keep its shape, colour, material and details exactly. Image 2 is the setting: place the product naturally in this place. Image 3 is the style reference: render the whole picture in its look (its colour palette, its light and its medium, for example paint or black-and-white film), but do not copy its objects. One finished advertising picture; the product is the large, clear hero in the centre, filling about a third of the frame. No text, no lettering, no logos, no watermark anywhere in the picture.

**再來一次，黑白膠片的樣子**

![雨夜窗邊的皮包，黑白畫面](https://asset.cuddler.ai/lab/ad-library/v1/972e966409d830a97f8c572541ddf249e77ff4cf7f212b9342f8164775adc310.jpg)

> Image 1 is the product: keep its shape, colour, material and details exactly. Image 2 is the setting: place the product naturally in this place. Image 3 is the style reference: render the whole picture in its look (its colour palette, its light and its medium, for example paint or black-and-white film), but do not copy its objects. One finished advertising picture; the product is the large, clear hero in the centre, filling about a third of the frame. No text, no lettering, no logos, no watermark anywhere in the picture.

| Studio，Pro | Studio，Ultra | 在 API |
| --- | --- | --- |
| **5** | **9** | **10** |

一次最多能帶的參考圖。在 Studio 裡，6 張以上要 Ultra。

## 選透明底，就沒有背景要摳

出來就是帶 alpha 通道的 PNG。難的地方最值得看：絨毛、玻璃、貓毛。這裡的棋盤格代表什麼都沒有。

**一根一根的絨毛**

![棋盤格上的蒲公英](https://asset.cuddler.ai/lab/ad-library/v1/d98a8ba3a289519baaacf18c4a277578b08844f004ca107e0f04399d2fccf805.jpg)

> Macro cut-out: a single dandelion seed head on a short stem, hundreds of fine white seed filaments radiating in a perfect sphere, every delicate hair sharp, soft studio light. Isolated single subject on a fully transparent background: no backdrop, no floor, no cast shadow, no frame. Keep the whole subject inside the central 55 percent of the frame with empty transparent space all around it. No lettering, words, numbers, labels or logos anywhere; every surface is plain. No watermark, no real brand marks, no recognisable real people.

**看得穿的玻璃**

![棋盤格上的一杯冰咖啡](https://asset.cuddler.ai/lab/ad-library/v1/71ef1f00cb4e74eaec36c5e9be88fd8958487e2da3af5eeb7abc6e575759d896.jpg)

> Product cut-out: a tall clear glass of iced coffee with milk swirling into it, clear ice cubes, water droplets of condensation on the glass and a sprig of fresh mint, crisp studio lighting showing the transparency and refraction of the glass. Isolated single subject on a fully transparent background: no backdrop, no floor, no cast shadow, no frame. Keep the whole subject inside the central 55 percent of the frame with empty transparent space all around it. No lettering, words, numbers, labels or logos anywhere; every surface is plain. No watermark, no real brand marks, no recognisable real people.

**貓毛和鬍鬚**

![棋盤格上的長毛橘貓](https://asset.cuddler.ai/lab/ad-library/v1/3b91a78243d5bcc2d296f285754c269fe1ae8a88c2965487dc683b9e302971a5.jpg)

> Pet product cut-out: a fluffy long-haired ginger cat sitting upright and looking slightly to the side, every strand of soft fur and the long whiskers sharply defined, warm studio light. Isolated single subject on a fully transparent background: no backdrop, no floor, no cast shadow, no frame. Keep the whole subject inside the central 55 percent of the frame with empty transparent space all around it. No lettering, words, numbers, labels or logos anywhere; every surface is plain. No watermark, no real brand marks, no recognisable real people.

**帶著散落水珠的酒花**

![棋盤格上濺起的紅酒](https://asset.cuddler.ai/lab/ad-library/v1/d6b8dfd618dddff4bf5be269c4f84c034c8f94b30d0d2ce50b77ed3cf16c0bd9.jpg)

> Beverage advertising cut-out: a crystal wine glass with red wine splashing up in a frozen crown, a few droplets suspended in the air, glossy highlights on the glass, high-speed studio photography. Isolated single subject on a fully transparent background: no backdrop, no floor, no cast shadow, no frame. Keep the whole subject inside the central 55 percent of the frame with empty transparent space all around it. No lettering, words, numbers, labels or logos anywhere; every surface is plain. No watermark, no real brand marks, no recognisable real people.

**細得像羽毛的乾草**

![棋盤格上的幹蒲葦花束](https://asset.cuddler.ai/lab/ad-library/v1/84148e5544dd6c3567e74644cc42331294a2dc26bba8e88b9c5fc0b625f72bda.jpg)

> Florist product cut-out: a loose bouquet of dried pampas grass plumes, bunny tails and small dried roses in soft cream, blush and terracotta tones, wrapped with a plain linen ribbon, feathery plumes sharply detailed. Isolated single subject on a fully transparent background: no backdrop, no floor, no cast shadow, no frame. Keep the whole subject inside the central 55 percent of the frame with empty transparent space all around it. No lettering, words, numbers, labels or logos anywhere; every surface is plain. No watermark, no real brand marks, no recognisable real people.

## 一句話，五樣東西

只用文字開始。

![陽光窗台上的苔蘚瓶，裡面有一座紅頂小屋](https://cuddler.ai/brand/model-showcase/seedream55-terrarium-65dc67098e.webp)

- *a tiny moss forest*
- *a miniature red-roofed cabin*
- *a winding stone path*
- *droplets of condensation on the glass*
- *caustic reflections on the white tiles*

## 一張圖多少錢

生成之前，Studio 會顯示準確的價格。帶參考圖會多一點。

| 尺寸 | 套餐 | Studio，一張圖 | API，每張 |
| --- | --- | --- | --- |
| 2K | Pro、Ultra | 10 積分 | $0.042 |

Studio 按積分計價；API 為美元標準價。

價格核對於 2026年12月28日，最新價格見「[模型頁](https://cuddler.ai/models/seedream-5-5)」。

## 圖已經差不多對了，就用它

別的活，交給別的模型。

- 喜歡的圖，只改一處：[Seedream 5.5](https://cuddler.ai/studio?tab=image&imageModel=seedream-5.5)
- 要 4K 尺寸：[Seedream 5](https://cuddler.ai/studio?tab=image&imageModel=seedream-5)
- 少花積分，快速打稿：[Seedream 5.0 Flash](https://cuddler.ai/studio?tab=image&imageModel=seedream-5-flash)
- 讓這張圖動起來：[Seedance 2.6](https://cuddler.ai/studio?agent=idea&model=seedance-2.6)

## 帶一張圖來，改一處試試

開啟 Studio 就選好了 Seedream 5.5，生成之前先看到價格。

[在 Studio 開啟](https://cuddler.ai/studio?tab=image&imageModel=seedream-5.5) · [用 API 呼叫](https://platform.cuddler.ai/docs/images) · [模型頁](https://cuddler.ai/models/seedream-5-5)
