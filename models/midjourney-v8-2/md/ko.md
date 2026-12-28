[English](en.md) · [简体中文](zh.md) · [繁體中文](zh-Hant.md) · [日本語](ja.md) · **한국어** · [Español](es.md) · [Français](fr.md) · [Deutsch](de.md) · [Português](pt.md) · [العربية](ar.md) · [Русский](ru.md) · [हिन्दी](hi.md)

[HTML](../html/ko.html)

# Midjourney V8.2

**한 줄을 넣으면, 네 장이 나와요.**

Midjourney V8.2는 프롬프트마다 서로 다른 해석 네 장을 1K나 2K로 내놓아요. --s, --chaos, --sref는 늘 그랬듯 맨 끝에 쓰면 돼요.

[Studio에서 열기](https://cuddler.ai/studio?tab=image&imageModel=midjourney-v8.2) · [API로 사용하기](https://platform.cuddler.ai/docs/images) · [모델 페이지](https://cuddler.ai/models/midjourney-v8-2)

![검은 절벽 위 불 켜진 하얀 등대, 안개로 변하는 파도](https://cuddler.ai/brand/model-showcase/midjourney82-basalt-lighthouse-b81a4bb781.webp)

한 번 실행해서 나온 네 장 가운데 하나예요. Cuddler에서 Midjourney V8.2로 만들었어요.

| 한 번에 | 캔버스 | 참조 이미지 | 파라미터 |
| --- | --- | --- | --- |
| **이미지 네 장** | **1K 또는 2K** | **최대 5장** | **--s, --chaos, --sref 등** |

## 글이 먼저, 대시는 맨 끝에

첫 대시 앞은 모두 화면 이야기예요. 그 뒤는 모두 Midjourney가 어떻게 그릴지에 대한 거예요.

- **장면** *A white lighthouse on a black basalt cliff at blue hour*
- **카메라가 하는 일** *long exposure waves turning to mist*
- **찾아볼 디테일 하나** *one warm window glowing*
- **Midjourney 스타일의 정도** *--s 300*
- **고정된 출발점** *--seed 8202*

```text
A white lighthouse on a black basalt cliff at blue hour, long exposure waves turning to mist, one warm window glowing, fine film grain --s 300 --seed 8202
```

## 짧은 말, 가득 찬 책상

영어 단어 열일곱 개와 파라미터 하나예요. 촛불, 해도, 두 번째 병은 모델이 스스로 넣었어요.

![유리병 속 범선, 곁에 놓인 나침반](https://cuddler.ai/brand/model-showcase/midjourney82-ship-in-bottle-4d9d8afff7.webp)

- *A wooden sailing ship inside a glass bottle*
- *on a captain's desk*
- *brass compass*
- *dusty sunbeam*

## 스타일을 덜하게, 아니면 더하게

--raw는 Midjourney 고유의 취향을 누르고, --s는 키워요.

**--raw --s 120, 세로**

![늘어진 식물과 나선 계단이 있는 콘크리트 도서관 아트리움](https://cuddler.ai/brand/model-showcase/midjourney82-library-atrium-dba55457a6.webp)

> Tall concrete library atrium with hanging gardens, tiny readers on spiral stairs, soft skylight, architectural photography --raw --s 120

**--raw --s 150, 인물**

![작업실에서 리넨 앞치마를 두르고 팔짱을 낀 도예가](https://cuddler.ai/brand/model-showcase/midjourney82-ceramic-artist-8c5b9cdbc5.webp)

> Editorial portrait of a ceramic artist in her fifties in a sunlit studio, clay dust floating in the window light, linen apron, 85mm lens, shallow depth of field --raw --s 150 --seed 8201

**--s 200, 정물**

![유리병 속 범선, 곁에 놓인 나침반](https://cuddler.ai/brand/model-showcase/midjourney82-ship-in-bottle-4d9d8afff7.webp)

> A wooden sailing ship inside a glass bottle on a captain's desk, brass compass, dusty sunbeam, photoreal --s 200

**--s 300, 풍경**

![검은 절벽 위 불 켜진 하얀 등대, 안개로 변하는 파도](https://cuddler.ai/brand/model-showcase/midjourney82-basalt-lighthouse-b81a4bb781.webp)

> A white lighthouse on a black basalt cliff at blue hour, long exposure waves turning to mist, one warm window glowing, fine film grain --s 300 --seed 8202

`21:9` `16:9` `3:2` `4:3` `5:4` `1:1` `4:5` `3:4` `2:3` `9:16`

화면비는 열 가지예요. --ar을 쓰는 대신 설정에서 고르세요.

## 한 번 실행하는 가격

생성하기 전에 Studio가 정확한 가격을 보여 주고, 참조 이미지는 그 가격에 포함돼요.

| 크기 | 플랜 | Studio, 이미지 1장 | API, 장당 |
| --- | --- | --- | --- |
| 1K | Ultra | 18 크레딧 | $0.12 |
| 2K | Ultra | 26 크레딧 | $0.165 |

Studio는 크레딧, API는 미국 달러 정가예요. 가격은 모두 한 번 실행하는 값이고, 한 번 실행하면 이미지 네 장이 나와요.

2026년 12월 28일 기준 가격이에요. 최신 가격: [모델 페이지](https://cuddler.ai/models/midjourney-v8-2)

## 아직 느낌을 찾고 있을 때 쓰세요

다른 작업에는 다른 모델이 어울려요.

- 아이디어 하나, 해석 네 가지: [Midjourney V8.2](https://cuddler.ai/studio?tab=image&imageModel=midjourney-v8.2)
- 간판에 들어갈 정확한 글자: [Nano Banana 3](https://cuddler.ai/studio?tab=image&imageModel=nano-banana-3)
- 마음에 드는 이미지에서 하나만 바꾸기: [Seedream 5.5](https://cuddler.ai/studio?tab=image&imageModel=seedream-5.5)
- 더 적은 크레딧으로 한 번에 한 장씩: [Seedream 5.0 Flash](https://cuddler.ai/studio?tab=image&imageModel=seedream-5-flash)

## 이미 써 둔 프롬프트를 가져오세요

Studio를 열면 Midjourney V8.2가 선택되어 있고, 생성하기 전에 가격을 보여 줘요.

[Studio에서 열기](https://cuddler.ai/studio?tab=image&imageModel=midjourney-v8.2) · [API로 사용하기](https://platform.cuddler.ai/docs/images) · [모델 페이지](https://cuddler.ai/models/midjourney-v8-2)
