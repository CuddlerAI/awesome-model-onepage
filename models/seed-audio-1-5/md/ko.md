[English](en.md) · [简体中文](zh.md) · [繁體中文](zh-Hant.md) · [日本語](ja.md) · **한국어** · [Español](es.md) · [Français](fr.md) · [Deutsch](de.md) · [Português](pt.md) · [العربية](ar.md) · [Русский](ru.md) · [हिन्दी](hi.md)

[HTML](../html/ko.html)

# Seed Audio 1.5

**장면을 쓰면, 공간 전체가 들려요.**

두 사람이 마지막 만두를 두고 다퉈요. 웍 소리, 사람들 소리, 밑에 깔린 음악까지 같은 프롬프트, 같은 테이크에서 나왔어요.

[Studio에서 열기](https://cuddler.ai/studio/tools/voiceover?modelId=seed-audio-1.5) · [API로 사용하기](https://platform.cuddler.ai/docs/audio)

[▶ 재생: 야시장에서 두 사람이 만두 하나를 두고 다툰다](https://cuddler.ai/lab/one-page-media/seed-audio-1-5/market.mp3) (0:10)

- `0:00` **Mia** Hey! That was the last dumpling.
- `0:03` **Leo** You were too slow.
- `0:04` **Mia** Unbelievable!
- `0:07` **Leo** Fine. Next plate is on me.

Seed Audio 1.5의 테이크 하나예요. 더하거나 섞은 것이 없어요.

| 한 테이크에 | 언어 | 최대 길이 | Studio에서 |
| --- | --- | --- | --- |
| **목소리, 음악, 효과음, 현장음** | **29개** | **Studio 60초, API 6분** | **Free 포함 모든 플랜** |

## 라디오 드라마 대본 한 쪽처럼 읽혀요

누가 말하는지, 어떤 목소리인지 쓰세요. 그다음 무슨 일이 언제 일어나는지 적으세요. 모델은 따옴표 안에 있는 말만 해요.

- **인물** *Mia: young adult female, bright mid-to-high voice, crisp articulation, playful and teasing.*
- **장소** *\[Background\] A busy night market food stall: low crowd chatter, plates clattering now and then.*
- **음악** *\[Music\] A mellow lo-fi hip-hop beat with a soft kick and a warm electric piano loop*
- **효과음 하나** *\[Sound Effect\] Oil hisses loudly in a hot wok*
- **대사와 연기 방법** *Mia (a short gasp of surprise, then she bursts out laughing): "Unbelievable!"*

```text
Slice-of-life audio drama at a night market food stall, about 10 seconds. Speak only the dialogue. Do not read character names, timecodes, or instructions aloud.
[Speakers]
Mia: young adult female, bright mid-to-high voice, crisp articulation, playful and teasing.
Leo: young adult male, warm mid-to-low voice, relaxed articulation, mock-innocent and amused.
[Timeline]
00:00-00:10 [Background] A busy night market food stall: low crowd chatter, plates clattering now and then.
00:00-00:10 [Music] A mellow lo-fi hip-hop beat with a soft kick and a warm electric piano loop, clearly audible from the first second but kept below the voices.
00:00-00:01 [Sound Effect] Oil hisses loudly in a hot wok, a sharp sizzling burst, close by.
00:01-00:03 Mia (indignant but playful): "Hey! That was the last dumpling."
00:03-00:05 Leo (mock-innocent, smug): "You were too slow."
00:05-00:07 Mia (a short gasp of surprise, then she bursts out laughing): "Unbelievable!"
00:07-00:09 Leo (laughing with her, warm): "Fine. Next plate is on me."
00:09-00:10 [Ending] The lo-fi beat plays on for a moment, then fades out softly.
```

## 모든 소리에 시간을 적으세요

위는 프롬프트에 쓴 것, 아래는 나온 결과예요. 첫 대사는 1.5초에 요청했고 1.54초에 시작해요. 엔진은 5.2초에 요청했고 약 5.8초에 들려요.

- **목소리** `0:01–0:02` *Engines green.*, `0:02–0:05` *Launch in three, two, one.*, `0:06–0:07` *Godspeed, Aurora.*
- **효과음** `0:00–0:01` *Two crisp switch clicks, then a rising power-up whine.*, `0:05–0:09` *A deep, rumbling roar of engines igniting*
- **음악** `0:05–0:09` *A soaring orchestral score with brass and strings enters and swells.*

[▶ 재생: 우주선이 카운트다운을 하고 이륙한다](https://cuddler.ai/lab/one-page-media/seed-audio-1-5/liftoff.mp3) (0:09)

대사마다 말할 시간을 충분히 주세요. 첫 버전에서는 카운트다운을 1.8초에 욱여넣었더니 2초를 넘겨 버렸어요.

```text
[0.0s:9.0s] Sci-fi audio drama in a spaceship cockpit: a low engine hum and soft console beeps throughout.
[0.0s:1.3s] Two crisp switch clicks, then a rising power-up whine.
A young adult woman, the pilot, with a low, steady, natural voice, focused and calm: [1.5s:2.5s] "Engines green."
The same pilot, counting down slowly, one number per second: [2.8s:5.2s] "Launch in three, two, one."
[5.2s:9.0s] A deep, rumbling roar of engines igniting, close and powerful, bursting in right after the word "one".
[5.6s:9.0s] A soaring orchestral score with brass and strings enters and swells.
A middle-aged man with a warm, resonant voice, heard over a slightly filtered radio, proud: [6.6s:7.8s] "Godspeed, Aurora."
[8.0s:9.0s] The roar recedes as the music resolves on one bright chord.
Speak only the quoted dialogue.
```

## 웃음 하나, 한숨 하나, 머뭇거림 하나

세 인물이 하나씩 맡아요. 지시는 대사 바로 앞, 괄호 안에 넣어요.

[▶ 재생: 여관 주인, 도적, 마법사가 한 테이블에 앉는다](https://cuddler.ai/lab/one-page-media/seed-audio-1-5/tavern.mp3) (0:10)

- `0:00` (hearty laughter first, then booming): "One table left. You two will have to share."<br>여관 주인이 첫마디 전에 1초 넘게 웃는다.
- `0:04` (a soft sigh before speaking, dry and amused): "I don't share. I negotiate."<br>도적은 한숨부터 쉰다.
- `0:07` (nervous, a hesitant pause after the first word): "I... can pay in spells?"<br>마법사가 한 단어를 말하고, 1초 동안 멈춘다.

## 대사 하나, 여섯 사람, 여섯 언어

“마지막 하나는 내 거야.” 대사마다 앞에 언어를 적으면, 이어지면서 말하는 사람이 바뀌어요.

[▶ 재생: 여섯 사람이 같은 대사를 여섯 언어로 말한다](https://cuddler.ai/lab/one-page-media/seed-audio-1-5/languages.mp3) (0:10)

- `0:00` The last one is mine!
- `0:01` 最後の一個は私の！
- `0:03` ¡El último es mío!
- `0:05` Le dernier est pour moi !
- `0:06` 마지막 하나는 내 거야!
- `0:08` Der letzte gehört mir!

## 장면 하나의 가격

Studio에서는 최대 60초짜리 테이크가 한 가지 가격이에요. API는 만든 길이만큼 초 단위로 요금을 받아요.

|  | Studio | API |
| --- | --- | --- |
| **Seed Audio 1.5** | 20 크레딧 한 테이크당 | $0.225 오디오 1분당 |

Studio는 크레딧, API는 미국 달러 정가예요.

2026년 12월 28일 기준 가격이에요. 최신 가격: [cuddler.ai/models](https://cuddler.ai/models)

## 공간의 소리가 중요할 때 쓰세요

다른 작업에는 다른 모델이 어울려요.

- 인물과 장소와 음악이 있는 장면: [Seed Audio 1.5](https://cuddler.ai/studio/tools/voiceover?modelId=seed-audio-1.5)
- 내 편집본에 깔 깨끗한 목소리 하나: [Eleven v4](https://cuddler.ai/studio/tools/voiceover?modelId=elevenlabs-v4)
- 중국어 내레이터: [Fish S2.1 Pro](https://cuddler.ai/studio/tools/voiceover?modelId=fish-s2.1-pro)
- 테이크마다 같은 목소리: [Gemini 3.8 Flash TTS](https://cuddler.ai/studio/tools/voiceover?modelId=gemini-3.8-flash-tts)

## 10초만 써 보세요

두 사람, 장소 하나, 소리 하나. Studio를 열면 Seed Audio 1.5가 선택되어 있고, 생성하기 전에 가격을 보여 줘요.

[Studio에서 열기](https://cuddler.ai/studio/tools/voiceover?modelId=seed-audio-1.5) · [API로 사용하기](https://platform.cuddler.ai/docs/audio)
