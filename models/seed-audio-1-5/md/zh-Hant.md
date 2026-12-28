[English](en.md) · [简体中文](zh.md) · **繁體中文** · [日本語](ja.md) · [한국어](ko.md) · [Español](es.md) · [Français](fr.md) · [Deutsch](de.md) · [Português](pt.md) · [العربية](ar.md) · [Русский](ru.md) · [हिन्दी](hi.md)

[HTML](../html/zh-Hant.html)

# Seed Audio 1.5

**寫一場戲，聽見整個房間。**

兩個人為最後一個餃子拌嘴。鍋聲、人聲，還有底下的音樂，都出自同一段 prompt、同一條錄音。

[在 Studio 開啟](https://cuddler.ai/studio/tools/voiceover?modelId=seed-audio-1.5) · [用 API 呼叫](https://platform.cuddler.ai/docs/audio)

[▶ 播放：夜市裡，兩個人為一個餃子拌嘴](https://cuddler.ai/lab/one-page-media/seed-audio-1-5/market.mp3) (0:10)

- `0:00` **Mia** Hey! That was the last dumpling.
- `0:03` **Leo** You were too slow.
- `0:04` **Mia** Unbelievable!
- `0:07` **Leo** Fine. Next plate is on me.

Seed Audio 1.5 一次出來的錄音，沒有加東西，也沒有再混音。

| 一條裡有 | 語言 | 最長 | 在 Studio |
| --- | --- | --- | --- |
| **人聲、音樂、音效、環境聲** | **29 種** | **Studio 60 秒，API 6 分鐘** | **所有套餐，含免費** |

## 寫法就像一頁廣播劇

先寫誰在說話、聲音什麼樣，再寫幾秒發生什麼。它只念引號裡的話。

- **人物** *Mia: young adult female, bright mid-to-high voice, crisp articulation, playful and teasing.*
- **地方** *\[Background\] A busy night market food stall: low crowd chatter, plates clattering now and then.*
- **音樂** *\[Music\] A mellow lo-fi hip-hop beat with a soft kick and a warm electric piano loop*
- **一個音效** *\[Sound Effect\] Oil hisses loudly in a hot wok*
- **一句台詞，加上演法** *Mia (a short gasp of surprise, then she bursts out laughing): "Unbelievable!"*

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

## 給每個聲音寫上時間

上面是我們寫的，下面是它做的。第一句寫在 1.5 秒，實際 1.54 秒開口；引擎寫在 5.2 秒，大約 5.8 秒才響。

- **人聲** `0:01–0:02` *Engines green.*, `0:02–0:05` *Launch in three, two, one.*, `0:06–0:07` *Godspeed, Aurora.*
- **音效** `0:00–0:01` *Two crisp switch clicks, then a rising power-up whine.*, `0:05–0:09` *A deep, rumbling roar of engines igniting*
- **音樂** `0:05–0:09` *A soaring orchestral score with brass and strings enters and swells.*

[▶ 播放：飛船倒計時，然後點火](https://cuddler.ai/lab/one-page-media/seed-audio-1-5/liftoff.mp3) (0:09)

給每句話留夠時間。我們第一版把倒計時塞進 1.8 秒，結果念超了兩秒。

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

## 一聲笑、一聲嘆氣、一次猶豫

三個角色，一人一個。演法寫在台詞前面的括號裡。

[▶ 播放：店主、盜賊和法師拼一張桌](https://cuddler.ai/lab/one-page-media/seed-audio-1-5/tavern.mp3) (0:10)

- `0:00` (hearty laughter first, then booming): "One table left. You two will have to share."<br>店主先笑了一秒多，才開口。
- `0:04` (a soft sigh before speaking, dry and amused): "I don't share. I negotiate."<br>盜賊先嘆一口氣。
- `0:07` (nervous, a hesitant pause after the first word): "I... can pay in spells?"<br>法師說了一個字，停了一秒。

## 同一句話，六個人，六種語言

「最後一個是我的。」在每句前面寫明語言，它就會一句換一個人。

[▶ 播放：六個人用六種語言說同一句話](https://cuddler.ai/lab/one-page-media/seed-audio-1-5/languages.mp3) (0:10)

- `0:00` The last one is mine!
- `0:01` 最後の一個は私の！
- `0:03` ¡El último es mío!
- `0:05` Le dernier est pour moi !
- `0:06` 마지막 하나는 내 거야!
- `0:08` Der letzte gehört mir!

## 一場戲多少錢

Studio 一條最長 60 秒，一個價。API 做幾秒，收幾秒的錢。

|  | Studio | API |
| --- | --- | --- |
| **Seed Audio 1.5** | 20 積分 / 條 | $0.225 每分鐘音訊 |

Studio 按積分計價；API 為美元標準價。

價格核對於 2026年12月28日，最新價格見「[cuddler.ai/models](https://cuddler.ai/models)」。

## 房間也要出聲的時候，用它

別的活，交給別的模型。

- 有人物、有地點、有音樂的一場戲：[Seed Audio 1.5](https://cuddler.ai/studio/tools/voiceover?modelId=seed-audio-1.5)
- 只要一個乾淨的人聲，放進自己的片子：[Eleven v4](https://cuddler.ai/studio/tools/voiceover?modelId=elevenlabs-v4)
- 中文旁白：[Fish S2.1 Pro](https://cuddler.ai/studio/tools/voiceover?modelId=fish-s2.1-pro)
- 每一條都要同一個聲音：[Gemini 3.8 Flash TTS](https://cuddler.ai/studio/tools/voiceover?modelId=gemini-3.8-flash-tts)

## 先寫十秒

兩個人，一個地方，一種聲音。開啟 Studio 就選好了 Seed Audio 1.5，生成之前先看到價格。

[在 Studio 開啟](https://cuddler.ai/studio/tools/voiceover?modelId=seed-audio-1.5) · [用 API 呼叫](https://platform.cuddler.ai/docs/audio)
