[English](en.md) · [简体中文](zh.md) · [繁體中文](zh-Hant.md) · [日本語](ja.md) · **한국어** · [Español](es.md) · [Français](fr.md) · [Deutsch](de.md) · [Português](pt.md) · [العربية](ar.md) · [Русский](ru.md) · [हिन्दी](hi.md)

[HTML](../html/ko.html)

# Seedance 2.6 · 30초를 한 번의 촬영으로

**ByteDance의 영상 모델**

배달원 한 명, 빛나는 소포 하나, 텍스트 프롬프트 하나. 이 30초는 Seedance 2.6이 사운드까지 한 번에 만들었어요. 편집하거나 이어 붙인 곳이 없어요.

[Studio에서 열기](https://cuddler.ai/studio/prompt/new?modelId=seedance-2.6) · [API 사용하기](https://platform.cuddler.ai/docs/videos)

[![30초 롱테이크. 배달원이 차고 경사로에서 나와 야시장을 지나 등대까지 달린다](../media/take.webp)](https://cuddler.ai/brand/blog/seedance26-thirty-second-take-1b48123b55.mp4)

[▶ 재생](https://cuddler.ai/brand/blog/seedance26-thirty-second-take-1b48123b55.mp4)

- 0:00 **차고 경사로** · 라이더를 마주 보며 뒤로 물러난다
- 0:04 **야시장** · 노점 사이를 뒷걸음으로 빠져나간다
- 0:08 **아직 야시장** · 거리를 벌리자 전조등이 보인다
- 0:13 **부두** · 라이더를 먼저 보내고 뒤로 돌아간다
- 0:20 **등대** · 오토바이가 멈추고 옆으로 흐른다
- 0:25 **지나온 길 전체** · 소포를 들어 올리고 카메라가 멀어진다

| 한 테이크 길이 | 해상도 | 참조 자료 | 사운드 |
| --- | --- | --- | --- |
| 4~30초 | 720p와 1080p, API에서는 4K까지 | 이미지 30장, 영상 10개, 사운드 10개 | 영상과 같은 렌더링에서 생성 |

## 카메라 지시 · 세 가지 지시를 쓴 순서대로

한 문장에 카메라가 할 일은 하나예요.

[![오토바이 배달원이 터널을 빠져나와 바다 위 다리로 올라선다](../media/tunnel.webp)](https://cuddler.ai/brand/model-showcase/seedance26-tunnel-bridge-5b567d9e5b.mp4)

[▶ 재생](https://cuddler.ai/brand/model-showcase/seedance26-tunnel-bridge-5b567d9e5b.mp4)

1. Chase low behind the rear wheel through a long tunnel, close enough to see water lift off the tyre while the ceiling lights streak past.<br>긴 터널에서 뒷바퀴를 낮게 바짝 따라간다. 타이어가 튀기는 물이 보일 만큼 가깝고, 천장 조명이 줄지어 스쳐 간다.
2. Rise over the rider's shoulder as the tunnel mouth grows, until the road ahead fills the frame.<br>터널 출구가 커지는 동안 라이더의 어깨 위로 올라가, 앞길이 화면을 가득 채운다.
3. Open onto the sea: the walls fall away, the bridge cables fan out, gulls scatter from the rail and a golden haze lies on the water at sunrise.<br>바다로 열린다. 벽이 사라지고 다리 케이블이 펼쳐지고, 갈매기가 난간에서 흩어지며, 해 뜰 녘 금빛 안개가 물 위에 깔린다.

## 움직임 · 이유가 있는 액션

이 프롬프트에는 “역동적”이라는 말이 없어요. 왜 그 일이 일어나는지만 썼어요. 끈이 풀려서 소포가 미끄러지고, 그래서 라이더가 손을 뒤로 뻗어요.

[![배달원이 오토바이로 젖은 옥상 사이를 뛰어넘으며 떨어지는 소포를 잡는다](../media/jump.webp)](https://cuddler.ai/brand/model-showcase/seedance26-roof-jump-3f13f10402.mp4)

[▶ 재생](https://cuddler.ai/brand/model-showcase/seedance26-roof-jump-3f13f10402.mp4)

| ![](../media/jump-1.webp) | ![](../media/jump-2.webp) | ![](../media/jump-3.webp) | ![](../media/jump-4.webp) | ![](../media/jump-5.webp) |
| --- | --- | --- | --- | --- |
| 1. 타이어가 바닥을 붙잡고 옥상 끝을 떠난다 | 2. 끈이 풀려 소포가 미끄러진다 | 3. 한 손은 핸들, 다른 손은 소포를 잡는다 | 4. 두 바퀴가 건너편 옥상에 닿는다 | 5. 타이어 밑에서 물이 터져 나온다 |

## 연기와 사운드 · 말보다 표정이 먼저 바뀌어요

두 사람이 문 두 개를 열어요. 사람도 목소리도 생성된 거예요. 대사, 입 모양, 문이 삐걱거리는 소리까지 한 번의 렌더링에서 나왔어요.

[![여자와 남자가 차례로 문을 열고, 배달원이 빛나는 소포를 건넨다](../media/doors.webp)](https://cuddler.ai/brand/blog/seedance26-two-doors-5bccd395e2.mp4)

[▶ 재생](https://cuddler.ai/brand/blog/seedance26-two-doors-5bccd395e2.mp4)

- **스페인어** · ¡Por fin! Gracias. · “드디어 왔네요! 고마워요.”<br>문틈에서는 경계하는 얼굴. 소포로 시선을 내린 뒤에야 미소가 번진다.
- **일본어** · 間に合った。ありがとう。 · “제때 왔네. 고마워요.”<br>소포를 보고 잠시 눈을 감았다가, 숨을 내쉬고 나서 말한다.

ByteDance가 밝힌 지원 언어는 11개예요. 표시된 두 언어가 이 클립에 나와요.

중국어 · 영어 · **스페인어** · 인도네시아어 · 말레이어 · 태국어 · 아랍어 · 포르투갈어 · 베트남어 · **일본어** · 한국어

## 참조 자료 · 이미지 열두 장, 역할은 하나씩

프롬프트는 이미지마다 한 번씩만 언급하고 어디에 쓰는지 적었어요.

[![배달원이 눈 덮인 산길에서 돌집 앞을 지나간다](../media/pass.webp)](https://cuddler.ai/brand/model-showcase/seedance26-mountain-pass-d8a647c2c6.mp4)

[▶ 재생](https://cuddler.ai/brand/model-showcase/seedance26-mountain-pass-d8a647c2c6.mp4)

| ![](../media/ref-01.webp) | ![](../media/ref-02.webp) | ![](../media/ref-03.webp) | ![](../media/ref-04.webp) |
| --- | --- | --- | --- |
| 1. 헬멧, 정면 | 2. 헬멧, 측면 | 3. 재킷 | 4. 장갑 |

| ![](../media/ref-05.webp) | ![](../media/ref-06.webp) | ![](../media/ref-07.webp) | ![](../media/ref-08.webp) |
| --- | --- | --- | --- |
| 5. 오토바이, 측면 | 6. 오토바이, 뒷면 | 7. 빛나는 소포 | 8. 산 |

| ![](../media/ref-09.webp) | ![](../media/ref-10.webp) | ![](../media/ref-11.webp) | ![](../media/ref-12.webp) |
| --- | --- | --- | --- |
| 9. 도로와 가드레일 | 10. 굽은 길의 돌집 | 11. 하늘 | 12. 색감만 |

클립 하나에 이미지 30장, 영상 10개, 사운드 10개까지 넣을 수 있어요. 이 클립은 표시된 12장을 썼어요.

## 해상도와 가격 · 720p로 시험하고, 남길 것만 크게

720p와 1080p는 Studio, Cuddler MCP, Cuddler API에서, 4K는 API에서만 쓸 수 있어요.

| 화면 | Studio 플랜 | Studio 5초 크레딧 | API 초당 가격 |
| --- | --- | --- | --- |
| **720p** (1280 × 720) | Pro 최대 15초, Ultra 최대 30초 | 165 | 약 $0.379 |
| **1080p** (1920 × 1080) | Ultra 최대 30초 | 405 | 약 $0.933 |
| **4K** (3840 × 2160) | Studio 미지원 | Studio 미지원 | 약 $1.516 |

API 가격은 16:9, 참조 영상이 없는 기준이에요. 참조 영상을 넣으면 Studio와 API 모두 가격이 올라가요. 2026년 12월 25일 기준 가격이에요. 최신 가격: [클립, 플랜, 크레딧](https://cuddler.ai/models/seedance-2-6)

## 프롬프트 · 네 부분을 늘 이 순서로

위 터널 샷에 쓴 프롬프트 전문이에요. 순서는 그대로 두고 이야기만 바꾸세요. 타임코드는 쓰지 마세요.

1. **화면** · 길이, 화면비, 질감을 한 줄에.
2. **누가, 무엇을** · 인물, 옷차림, 들고 있는 물건.
3. **일어나는 일** · 한 문장에 동작 하나, 일어나는 순서대로.
4. **사운드, 그다음 제한** · 듣고 싶은 것을 먼저, 보고 싶지 않은 것을 나중에.

```text
6 seconds, 16:9. Photoreal, cinematic, 35mm film look, one continuous shot.

One adult courier: a full-face helmet whose mirrored visor hides the face completely, a mustard-yellow riding jacket, a softly glowing amber parcel strapped to the back, a matte-black motorcycle with no branding.

Chase low behind the rear wheel through a long tunnel, close enough to see water lift off the tyre while the ceiling lights streak past. Rise over the rider's shoulder as the tunnel mouth grows, until the road ahead fills the frame. Open onto the sea: the walls fall away, the bridge cables fan out, gulls scatter from the rail and a golden haze lies on the water at sunrise.

The engine is hard and close inside the tunnel, then lets go into wind, waves and gulls. No music, no text, no subtitles, no logos, no licence plates.
```

## 모델 고르기 · 다른 모델이 더 맞을 때

Seedance 2.6은 남겨 둘 한 편을 위한 모델이에요. 그 전 단계라면 아래 모델이 더 저렴해요.

- 480p로 빠른 초안 · [Seedance 2.5 Flash](https://cuddler.ai/models/seedance-2-5-flash)
- 480p 미리보기를 같은 클립 그대로 1080p로 · [Seedance 2.5](https://cuddler.ai/models/seedance-2-5)

## 내 장면으로 해 보세요

Studio에서 Seedance 2.6을 쓰려면 Pro나 Ultra가 필요해요. 생성을 누르기 전에 Studio가 가격을 보여 줘요.

[Studio에서 열기](https://cuddler.ai/studio/prompt/new?modelId=seedance-2.6) · [API 사용하기](https://platform.cuddler.ai/docs/videos) · [가이드 읽기](https://cuddler.ai/docs/seedance-2-6-guide) · [출시 글 읽기](https://cuddler.ai/blog/seedance-2-6-on-cuddler) · [클립, 플랜, 크레딧](https://cuddler.ai/models/seedance-2-6)
