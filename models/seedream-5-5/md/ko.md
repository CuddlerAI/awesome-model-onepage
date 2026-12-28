[English](en.md) · [简体中文](zh.md) · [繁體中文](zh-Hant.md) · [日本語](ja.md) · **한국어** · [Español](es.md) · [Français](fr.md) · [Deutsch](de.md) · [Português](pt.md) · [العربية](ar.md) · [Русский](ru.md) · [हिन्दी](hi.md)

[HTML](../html/ko.html)

# Seedream 5.5

**하나만 바꾸고, 거리는 그대로.**

Seedream 5.5는 2K로 이미지를 만들고 편집해요. 무엇이 바뀌고 무엇이 남아야 하는지 말한 다음, 거기서부터 이어 가세요.

[Studio에서 열기](https://cuddler.ai/studio?tab=image&imageModel=seedream-5.5) · [API로 사용하기](https://platform.cuddler.ai/docs/images) · [모델 페이지](https://cuddler.ai/models/seedream-5-5)

![낙타색 코트를 입은 여자가 공원 울타리 앞을 지나간다, 목도리는 겨자색](https://asset.cuddler.ai/lab/ad-library/v1/57e53a121684d900ae393d02f88e0d3f058fd16840dd2d1535ee839f4a0acf99.jpg)

![같은 거리, 같은 걸음, 코트는 짙은 회색이고 목도리는 빨간색](https://asset.cuddler.ai/lab/ad-library/v1/5766f223967dd4ab192073d9d88983ff2868cbdfeb65b99e3026bff12e430ee3.jpg)

![같은 거리, 같은 걸음, 옆구리에 황갈색 가방을 메고 있다](https://asset.cuddler.ai/lab/ad-library/v1/de55b9cd62fd391ec08d358e13d0ec59eeedf2aba26f67dd2a57cbbe1e51e761.jpg)

원본 이미지 하나에 편집 세 번이에요. 목도리, 코트, 가방을 바꿨어요. Cuddler에서 Seedream 5.5로 만들었어요.

| Studio 캔버스 | 참조 이미지 | 배경 | 플랜 |
| --- | --- | --- | --- |
| **2K** | **최대 9장** | **일반 또는 투명 PNG** | **Pro와 Ultra** |

## 바꿀 것을 말하고, 남길 것을 말하세요.

프롬프트에서 바꿔 달라고 한 건 소파뿐이에요. 테이블, 램프, 바닥에 비친 빛은 그대로 둘 것으로 적었어요.

| 원본 | 편집본 |
| --- | --- |
| ![회색 소파가 있는 밝은 거실](../media/sofa-before.webp) | ![짙은 초록 벨벳 소파가 놓인 같은 거실](../media/sofa-after.webp) |

- **바꿀 것 하나** *Change only the sofa fabric to dark green velvet, keeping the sofa's shape and size.*
- **그대로 둘 것** *Keep the room layout, the coffee table and vase, the floor lamp, the rug, the walls and the daylight exactly as in image 1.*
- **화면 틀** *Keep the framing, the camera angle, the lighting and every detail not named above exactly as in image 1.*

```text
Use image 1 as the picture to edit. Change only the sofa fabric to dark green velvet, keeping the sofa's shape and size. Keep the room layout, the coffee table and vase, the floor lamp, the rug, the walls and the daylight exactly as in image 1. Keep the framing, the camera angle, the lighting and every detail not named above exactly as in image 1. No text, no logos, no watermark.
```

## 빨간 신발 끈. 크루아상. 더 따뜻한 벽.

모두 완성된 이미지 한 장과, 바꿀 것 하나를 적은 한 줄에서 시작했어요.

**하얀 신발 끈을 빨간색으로**

![둥근 받침대 위, 빨간 끈을 맨 하얀 스니커즈](https://asset.cuddler.ai/lab/ad-library/v1/63d4645a2b9245769cbe01442b68ebaaea591359c32897fba9ce7514210ac651.jpg)

> Use image 1 as the picture to edit. Change only the laces: make them bright red. Keep the rest of the sneaker, the plinth, the cobalt-blue background, the light and the shadow exactly as in image 1. Keep the framing, the camera angle, the lighting and every detail not named above exactly as in image 1. No text, no logos, no watermark.

**커피 곁에 크루아상 하나**

![대리석 위의 라테 한 잔과 곁에 놓인 크루아상](https://asset.cuddler.ai/lab/ad-library/v1/de5128a8752c27bcd89143f2be4449ce7d505baf6cc34634d7807e69a13b807f.jpg)

> Use image 1 as the picture to edit. Add one thing only: a golden croissant on a small plain white plate on the table to the right of the cup. Keep the cup, the saucer, the latte art, the spoon, the marble table and the blurred café behind exactly as in image 1. Keep the framing, the camera angle, the lighting and every detail not named above exactly as in image 1. No text, no logos, no watermark.

**하얀 벽을 테라코타색으로**

![테라코타색 벽 앞의 회색 소파](https://asset.cuddler.ai/lab/ad-library/v1/0131ebac1b2fd28c243f59595320a6208d2514cec5777a7191468dafe483c37d.jpg)

> Use image 1 as the picture to edit. Change only the colour of the wall behind the sofa to a warm terracotta. Keep the sofa, the coffee table and vase, the floor lamp, the rug, the window and the daylight exactly as in image 1. Keep the framing, the camera angle, the lighting and every detail not named above exactly as in image 1. No text, no logos, no watermark.

**종이 램프를 황동 램프로**

![회색 소파 위로 드리운 황동 아치형 램프](https://asset.cuddler.ai/lab/ad-library/v1/b140791f1aaa879f3adcc72859a535458c938876473bab3502075205142198c6.jpg)

> Use image 1 as the picture to edit. Replace only the white paper floor lamp with a tall brushed-brass arc floor lamp standing in the same spot. Keep the sofa, the coffee table and vase, the rug, the walls, the window and the daylight exactly as in image 1. Keep the framing, the camera angle, the lighting and every detail not named above exactly as in image 1. No text, no logos, no watermark.

**대리석 테이블을 호두나무로**

![짙은 호두나무 테이블 위의 라테 한 잔](https://asset.cuddler.ai/lab/ad-library/v1/273248bdda14d54869d5adcf543602d0d4368592c6c3c34d367f3d36056b238e.jpg)

> Use image 1 as the picture to edit. Change only the table top from white marble to dark walnut wood. Keep the cup, the saucer, the latte art, the spoon, the light and the blurred café behind exactly as in image 1. Keep the framing, the camera angle, the lighting and every detail not named above exactly as in image 1. No text, no logos, no watermark.

## 물건 하나, 장소 하나, 화풍 하나

참조 이미지 세 장에 역할이 하나씩 있어요. 꽃병은 모양을 지키고, 창문은 비를 데려오고, 서양배 그림은 붓놀림만 빌려줘요.

| ![흰 배경의 세이지그린 꽃병](../media/vase.webp) | ![뒤로 도시 불빛이 보이는 밤의 젖은 창턱](../media/window.webp) | ![서양배 두 개와 물병을 그린 과슈화](../media/pears.webp) |
| --- | --- | --- |
| 제품 | 장소 | 화풍 |

![비 내리는 창턱 위의 꽃병을 그린 과슈화](https://asset.cuddler.ai/lab/ad-library/v1/771c3035938c2b650e4028f95adcc1d1da5172a67d279a03f4f676a06107eb10.jpg)

나온 결과. 그 창턱에 놓인 꽃병을, 그 물감으로.

**모래 언덕의 가방, 따뜻한 화보풍 빛**

![모래 언덕 사이 바위 위의 황갈색 가죽 가방](https://asset.cuddler.ai/lab/ad-library/v1/7739e1d02f7cd152b91912adb90de93b24ec7ee5826155c309f21177c6748827.jpg)

> Image 1 is the product: keep its shape, colour, material and details exactly. Image 2 is the setting: place the product naturally in this place. Image 3 is the style reference: render the whole picture in its look (its colour palette, its light and its medium, for example paint or black-and-white film), but do not copy its objects. One finished advertising picture; the product is the large, clear hero in the centre, filling about a third of the frame. No text, no lettering, no logos, no watermark anywhere in the picture.

**비 내리는 창가의 같은 가방**

![밤의 젖은 창턱 위에 놓인 가방](https://asset.cuddler.ai/lab/ad-library/v1/c19762d4d936c034dc52cf64c1588a247dc001e43698d3537af972b1fbf4d3ef.jpg)

> Image 1 is the product: keep its shape, colour, material and details exactly. Image 2 is the setting: place the product naturally in this place. Image 3 is the style reference: render the whole picture in its look (its colour palette, its light and its medium, for example paint or black-and-white film), but do not copy its objects. One finished advertising picture; the product is the large, clear hero in the centre, filling about a third of the frame. No text, no lettering, no logos, no watermark anywhere in the picture.

**그리고 흑백 영화 스틸로 한 번 더**

![비 내리는 창가의 가방, 흑백](https://asset.cuddler.ai/lab/ad-library/v1/972e966409d830a97f8c572541ddf249e77ff4cf7f212b9342f8164775adc310.jpg)

> Image 1 is the product: keep its shape, colour, material and details exactly. Image 2 is the setting: place the product naturally in this place. Image 3 is the style reference: render the whole picture in its look (its colour palette, its light and its medium, for example paint or black-and-white film), but do not copy its objects. One finished advertising picture; the product is the large, clear hero in the centre, filling about a third of the frame. No text, no lettering, no logos, no watermark anywhere in the picture.

| Studio, Pro | Studio, Ultra | API에서 |
| --- | --- | --- |
| **5** | **9** | **10** |

요청 한 번에 넣을 수 있는 참조 이미지예요. Studio에서 여섯 장 이상 넣으려면 Ultra가 필요해요.

## 투명을 고르면, 지울 배경이 없어요

이미지는 진짜 alpha 채널이 있는 PNG로 나와요. 눈여겨볼 곳은 어려운 부분이에요. 씨앗의 솜털, 유리, 털. 여기 보이는 체크무늬는 아무것도 없다는 표시예요.

**솜털 한 올 한 올**

![체크무늬 배경 위의 민들레 홀씨](https://asset.cuddler.ai/lab/ad-library/v1/d98a8ba3a289519baaacf18c4a277578b08844f004ca107e0f04399d2fccf805.jpg)

> Macro cut-out: a single dandelion seed head on a short stem, hundreds of fine white seed filaments radiating in a perfect sphere, every delicate hair sharp, soft studio light. Isolated single subject on a fully transparent background: no backdrop, no floor, no cast shadow, no frame. Keep the whole subject inside the central 55 percent of the frame with empty transparent space all around it. No lettering, words, numbers, labels or logos anywhere; every surface is plain. No watermark, no real brand marks, no recognisable real people.

**비쳐 보이는 유리**

![체크무늬 배경 위의 아이스커피 한 잔](https://asset.cuddler.ai/lab/ad-library/v1/71ef1f00cb4e74eaec36c5e9be88fd8958487e2da3af5eeb7abc6e575759d896.jpg)

> Product cut-out: a tall clear glass of iced coffee with milk swirling into it, clear ice cubes, water droplets of condensation on the glass and a sprig of fresh mint, crisp studio lighting showing the transparency and refraction of the glass. Isolated single subject on a fully transparent background: no backdrop, no floor, no cast shadow, no frame. Keep the whole subject inside the central 55 percent of the frame with empty transparent space all around it. No lettering, words, numbers, labels or logos anywhere; every surface is plain. No watermark, no real brand marks, no recognisable real people.

**털과 수염**

![체크무늬 배경 위의 털이 긴 주황색 고양이](https://asset.cuddler.ai/lab/ad-library/v1/3b91a78243d5bcc2d296f285754c269fe1ae8a88c2965487dc683b9e302971a5.jpg)

> Pet product cut-out: a fluffy long-haired ginger cat sitting upright and looking slightly to the side, every strand of soft fur and the long whiskers sharply defined, warm studio light. Isolated single subject on a fully transparent background: no backdrop, no floor, no cast shadow, no frame. Keep the whole subject inside the central 55 percent of the frame with empty transparent space all around it. No lettering, words, numbers, labels or logos anywhere; every surface is plain. No watermark, no real brand marks, no recognisable real people.

**방울이 흩어지는 와인**

![체크무늬 배경 위, 잔에서 튀어 오르는 레드 와인](https://asset.cuddler.ai/lab/ad-library/v1/d6b8dfd618dddff4bf5be269c4f84c034c8f94b30d0d2ce50b77ed3cf16c0bd9.jpg)

> Beverage advertising cut-out: a crystal wine glass with red wine splashing up in a frozen crown, a few droplets suspended in the air, glossy highlights on the glass, high-speed studio photography. Isolated single subject on a fully transparent background: no backdrop, no floor, no cast shadow, no frame. Keep the whole subject inside the central 55 percent of the frame with empty transparent space all around it. No lettering, words, numbers, labels or logos anywhere; every surface is plain. No watermark, no real brand marks, no recognisable real people.

**깃털처럼 가는 마른 풀**

![체크무늬 배경 위의 마른 팜파스그래스 다발](https://asset.cuddler.ai/lab/ad-library/v1/84148e5544dd6c3567e74644cc42331294a2dc26bba8e88b9c5fc0b625f72bda.jpg)

> Florist product cut-out: a loose bouquet of dried pampas grass plumes, bunny tails and small dried roses in soft cream, blush and terracotta tones, wrapped with a plain linen ribbon, feathery plumes sharply detailed. Isolated single subject on a fully transparent background: no backdrop, no floor, no cast shadow, no frame. Keep the whole subject inside the central 55 percent of the frame with empty transparent space all around it. No lettering, words, numbers, labels or logos anywhere; every surface is plain. No watermark, no real brand marks, no recognisable real people.

## 문장 하나, 찾아볼 것 다섯

글만 가지고 시작해요.

![햇살 드는 창턱 위, 빨간 지붕의 작은 오두막이 든 이끼 테라리엄](https://cuddler.ai/brand/model-showcase/seedream55-terrarium-65dc67098e.webp)

- *a tiny moss forest*
- *a miniature red-roofed cabin*
- *a winding stone path*
- *droplets of condensation on the glass*
- *caustic reflections on the white tiles*

## 이미지 한 장의 가격

생성하기 전에 Studio가 정확한 가격을 보여 줘요. 참조 이미지를 넣으면 조금 더 들어요.

| 크기 | 플랜 | Studio, 이미지 1장 | API, 장당 |
| --- | --- | --- | --- |
| 2K | Pro, Ultra | 10 크레딧 | $0.042 |

Studio는 크레딧, API는 미국 달러 정가예요.

2026년 12월 28일 기준 가격이에요. 최신 가격: [모델 페이지](https://cuddler.ai/models/seedream-5-5)

## 이미지가 거의 완성됐을 때 쓰세요

다른 작업에는 다른 모델이 어울려요.

- 마음에 드는 이미지에서 하나만 바꾸기: [Seedream 5.5](https://cuddler.ai/studio?tab=image&imageModel=seedream-5.5)
- 4K 캔버스: [Seedream 5](https://cuddler.ai/studio?tab=image&imageModel=seedream-5)
- 더 적은 크레딧으로 뽑는 빠른 초안: [Seedream 5.0 Flash](https://cuddler.ai/studio?tab=image&imageModel=seedream-5-flash)
- 완성한 이미지를 움직이게 하기: [Seedance 2.6](https://cuddler.ai/studio?agent=idea&model=seedance-2.6)

## 이미지를 가져와, 하나만 바꿔 보세요.

Studio를 열면 Seedream 5.5가 선택되어 있고, 생성하기 전에 가격을 보여 줘요.

[Studio에서 열기](https://cuddler.ai/studio?tab=image&imageModel=seedream-5.5) · [API로 사용하기](https://platform.cuddler.ai/docs/images) · [모델 페이지](https://cuddler.ai/models/seedream-5-5)
