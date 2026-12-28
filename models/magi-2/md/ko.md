[English](en.md) · [简体中文](zh.md) · [繁體中文](zh-Hant.md) · [日本語](ja.md) · **한국어** · [Español](es.md) · [Français](fr.md) · [Deutsch](de.md) · [Português](pt.md) · [العربية](ar.md) · [Русский](ru.md) · [हिन्दी](hi.md)

[HTML](../html/ko.html)

# MAGI-2

**30초 동안 아무도 컷을 외치지 않아요.**

MAGI-2는 1080p로 4~30초 테이크 하나를 만들어요. 목소리, 공간의 소리, 화면이 모두 같은 렌더링에서 나와요.

[Studio에서 열기](https://cuddler.ai/studio?agent=idea&model=magi-2) · [API로 사용하기](https://platform.cuddler.ai/docs/videos) · [모델 페이지](https://cuddler.ai/models/magi-2)

[![한 테이크 안에서 노란 비옷을 입은 여자가 야시장에 들어가 국수 한 그릇을 받고, 맛을 본 뒤 카메라를 보고 말한다](../media/walk-poster.webp)](https://cuddler.ai/lab/one-page-media/magi-2/walk.mp4)

[▶ 재생](https://cuddler.ai/lab/one-page-media/magi-2/walk.mp4)

MAGI-2로 만든 30초 테이크 하나이고, 소리도 그 렌더링에서 나왔어요. 소리를 켜 보세요. 0:10에 두 사람이 말을 해요.

| 한 테이크 | 크기 | 시작점 | 사운드 |
| --- | --- | --- | --- |
| **4~30초** | **1080p, 화면비 6가지** | **텍스트, 첫 프레임, 또는 첫·마지막 프레임** | **대사, 효과음, 음악까지 함께 렌더링** |

## 프롬프트에 네 대목, 테이크에도 네 대목.

프롬프트는 몇 초짜리 구간마다 할 일을 정해 줬어요. 테이크는 그 순서를 따라가고, 첫입과 마지막 대사는 요청한 시점 가까이에 나와요.

[![한 테이크 안에서 노란 비옷을 입은 여자가 야시장에 들어가 국수 한 그릇을 받고, 맛을 본 뒤 카메라를 보고 말한다](../media/walk-poster.webp)](https://cuddler.ai/lab/one-page-media/magi-2/walk.mp4)

[▶ 재생](https://cuddler.ai/lab/one-page-media/magi-2/walk.mp4)

- `0:00` *The camera follows close behind a young woman in a yellow raincoat as she walks into the market* 프롬프트에서는 0:00부터.
- `0:07` *The cook slides a bowl across the counter* 프롬프트에서는 0:06부터. 요리사가 말하는 건 0:10.
- `0:14` *The camera arcs around to her face as she takes the first bite* 프롬프트에서는 0:14부터. 같은 샷이 정면까지 돌아와 있다.
- `0:21` *She turns, looks straight into the lens, lifts the bowl a little* 프롬프트에서는 0:22부터. “You should try this.”
- `0:26` *The camera slowly pulls back and rises to show the whole glowing street* 위로 올라가 노점 지붕을 넘는다.

## 따옴표 안에 쓰면, 누군가 말해요.

불도그는 정지 이미지 한 장에서 시작했고, 소녀는 글만으로 만들었어요.

[![회색 정장을 입은 불도그가 저녁 식탁에서 셰프 모자를 쓴 작은 곰에게 말한다](../media/dinner-poster.webp)](https://cuddler.ai/lab/one-page-media/magi-2/dinner.mp4)

[▶ 재생](https://cuddler.ai/lab/one-page-media/magi-2/dinner.mp4)

- `0:01` 영어: **My compliments to the chef.** 셰프에게 찬사를 전해 주세요. 프롬프트에 쓴 것은 “a deep, dry voice”, 낮고 건조한 목소리. 씹던 것부터 마저 씹는다.

[![애니메이션풍으로 그린, 은발에 빨간 목도리를 두른 소녀가 기차 승강장에서 돌아서며 말한다](../media/platform-poster.webp)](https://cuddler.ai/lab/one-page-media/magi-2/platform.mp4)

[▶ 재생](https://cuddler.ai/lab/one-page-media/magi-2/platform.mp4)

- `0:04` 영어: **You’re late. I saved you a seat.** 늦었네. 네 자리 맡아 뒀어. 손그림풍, 세로 화면, 10초. 열차가 지나가고 소녀가 돌아선다. 문은 말이 끝난 뒤에 열린다.

## 여기는 거리. 저기는 시계. 이제 이어 주세요.

닮은 데가 하나도 없는 이미지 두 장, 그리고 둘을 이을 5초예요. 카메라는 스스로 창가까지 가고, 중간쯤에서 넘어가는 순간은 부드러운 디졸브예요.

| ![젖은 자갈길에 빨간 자전거가 서 있는 청록색 가게 앞](https://platform.cuddler.ai/explore/showcases-2026-10-16/vidu-q4-preview-9125f6f534/input.jpg) | ![안에 작은 천문대가 들어 있는, 뚜껑이 열린 금색 회중시계](https://platform.cuddler.ai/explore/showcases-2026-10-17/runway-gen4-turbo-4f160be619/input.jpg) |
| --- | --- |
| 첫 프레임 | 마지막 프레임 |

[![화면이 비 오는 거리에서 상점 유리창을 지나 책상 위 회중시계로 옮겨 간다](../media/window-poster.webp)](https://cuddler.ai/lab/one-page-media/magi-2/window.mp4)

[▶ 재생](https://cuddler.ai/lab/one-page-media/magi-2/window.mp4)

나온 결과. 빗소리가 잦아들며 째깍 소리로 바뀐다.

## 초 단위로 내고, 최대 30초까지.

크기는 1080p 하나뿐이라, 가격을 움직이는 건 길이밖에 없어요.

|  | 4 초 | 5 초 | 10 초 | 15 초 | 20 초 | 25 초 | 30 초 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| **1080p** | 44 크레딧 | 55 크레딧 | 110 크레딧 | 165 크레딧 | 220 크레딧 | 275 크레딧 | 330 크레딧 |

크레딧은 Studio에서 클립 하나를 만드는 값이고, 사운드가 포함돼요. Pro는 최대 15초, 더 긴 클립은 Ultra에서 만들 수 있어요.

| 크기 | 플랜 | Studio, 5초 클립 | API, 초당 |
| --- | --- | --- | --- |
| 1080p | Pro, Ultra | 55 크레딧 | $0.12 |

Studio는 크레딧, API는 미국 달러 정가예요.

`21:9` `16:9` `4:3` `1:1` `3:4` `9:16`

여섯 가지 모두 1080p.

2026년 12월 28일 기준 가격이에요. 최신 가격: [모델 페이지](https://cuddler.ai/models/magi-2)

## 촬영 일정표처럼 쓰세요.

30초 테이크에 쓴 프롬프트 전문이에요. 규칙, 네 개의 시간 구간, 그다음이 소리예요.

- **규칙과 장소** *One continuous 30-second shot, single take, no cuts. A night market street just after rain, neon signs reflected in puddles, photorealistic.*
- **걸어 들어가기** *0:00-0:06 - The camera follows close behind a young woman in a yellow raincoat as she walks into the market; steam rises from food stalls on both sides.*
- **말하기** *0:06-0:14 - She stops at a noodle stall. The cook slides a bowl across the counter and says: "Extra spicy, like always." She laughs and answers: "You remember."*
- **맛보기** *0:14-0:22 - The camera arcs around to her face as she takes the first bite and her eyes widen; a paper lantern sways above her.*
- **말을 걸고, 떠나기** *0:22-0:30 - She turns, looks straight into the lens, lifts the bowl a little and says: "You should try this." The camera slowly pulls back and rises to show the whole glowing street.*
- **들리는 소리** *Sound: sizzling woks, crowd murmur, water dripping from awnings, their voices, soft distant music.*

```text
One continuous 30-second shot, single take, no cuts. A night market street just after rain, neon signs reflected in puddles, photorealistic.
0:00-0:06 - The camera follows close behind a young woman in a yellow raincoat as she walks into the market; steam rises from food stalls on both sides.
0:06-0:14 - She stops at a noodle stall. The cook slides a bowl across the counter and says: "Extra spicy, like always." She laughs and answers: "You remember."
0:14-0:22 - The camera arcs around to her face as she takes the first bite and her eyes widen; a paper lantern sways above her.
0:22-0:30 - She turns, looks straight into the lens, lifts the bowl a little and says: "You should try this." The camera slowly pulls back and rises to show the whole glowing street.
Sound: sizzling woks, crowd murmur, water dripping from awnings, their voices, soft distant music.
```

## 다른 모델을 고를 때.

MAGI-2는 사람들이 말을 하는 긴 테이크 하나를 위한 모델이에요.

- 얼굴이나 제품을 위한 참조 이미지 묶음: [Seedance 2.6](https://cuddler.ai/models/seedance-2-6)
- 더 작은 크기로 빠르게 뽑는 초안: [Kling 4.0 Flash](https://cuddler.ai/models/kling-4-0-flash)
- Plus 플랜부터 쓸 수 있는 최대 15초 클립: [Seedance 2.0](https://cuddler.ai/models/seedance-2-0)

## 30초를 드릴게요. 누가 먼저 말할까요?

Studio를 열면 MAGI-2가 선택되어 있고, 생성하기 전에 가격을 보여 줘요.

[Studio에서 열기](https://cuddler.ai/studio?agent=idea&model=magi-2) · [API로 사용하기](https://platform.cuddler.ai/docs/videos) · [모델 페이지](https://cuddler.ai/models/magi-2)
