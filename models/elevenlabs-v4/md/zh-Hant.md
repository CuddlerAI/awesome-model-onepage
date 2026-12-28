[English](en.md) · [简体中文](zh.md) · **繁體中文** · [日本語](ja.md) · [한국어](ko.md) · [Español](es.md) · [Français](fr.md) · [Deutsch](de.md) · [Português](pt.md) · [العربية](ar.md) · [Русский](ru.md) · [हिन्दी](hi.md)

[HTML](../html/zh-Hant.html)

# Eleven v4

**括號裡的，是說給演員聽的。**

寫好台詞，把指示放進方括號。Eleven v4 照指示去演，只念台詞。

[在 Studio 開啟](https://cuddler.ai/studio/tools/voiceover?modelId=elevenlabs-v4) · [用 API 呼叫](https://platform.cuddler.ai/docs/audio) · [模型頁](https://cuddler.ai/models/elevenlabs-v4)

[▶ 播放：天文台的小故事，先是耳語，後來恢復正常聲音](https://platform.cuddler.ai/explore/showcases-2026-10-11/elevenlabs-v4-e409463c51/sample.mp3) (0:13)

- `0:00` \[whispers\] The observatory had been silent for a hundred years.
- `0:03` \[pause\] Then, just before dawn, one golden light appeared among the stars.
- `0:09` \[warmly\] Someone, somewhere, was finally answering.

Cuddler 用 Eleven v4 做的，輸入的就是這些字，包括括號。

| 一次 | Studio 裡的聲音 | 多人對話 | 在 Studio |
| --- | --- | --- | --- |
| **最多 2,000 字元** | **Rachel、Adam、Bella** | **API 支援，最多 10 個聲音** | **所有套餐，含免費** |

## 耳語，看得出來

看聲波。第一句明顯矮一截，我們量過，比下一句低大約 4 分貝。接著是半秒多的安靜，正是稿子裡寫停頓的地方。

[▶ 播放：天文台的小故事，先是耳語，後來恢復正常聲音](https://platform.cuddler.ai/explore/showcases-2026-10-11/elevenlabs-v4-e409463c51/sample.mp3) (0:13)

- `0:00` \[whispers\] The observatory had been silent for a hundred years.<br>更輕，氣聲更多。
- `0:03` \[pause\]<br>安靜了 0.6 秒。
- `0:04` Then, just before dawn, one golden light appeared among the stars.<br>沒有括號，恢復正常音量。
- `0:09` \[warmly\] Someone, somewhere, was finally answering.<br>最後一句，最後一個指示。

## 同一家的三個型號

v4 會演，價格也最高。v4 Turbo 和 Flash v2.5 便宜一些，在 API 上一次能念 10,000 個字元。

- **Eleven v4** 需要演的時候用。 [▶ 播放](https://platform.cuddler.ai/explore/showcases-2026-10-11/elevenlabs-v4-e409463c51/sample.mp3)
- **Eleven v4 Turbo** 平平實實講一個故事。這裡用的是 API 裡的 Daniel。 [▶ 播放](https://platform.cuddler.ai/explore/showcases-2026-10-16/elevenlabs-v4-turbo-245bbb5ae7/sample.mp3)
- **Eleven Flash v2.5** 廣播、問候，或者應用裡的一句提示。 [▶ 播放](https://platform.cuddler.ai/explore/showcases-2026-10-11/elevenlabs-flash-v2.5-b55474b3c7/sample.mp3)

## 指示寫短，挨著那句台詞

把這段稿子拿去改字，括號留在原處。

- **怎麼說** *\[whispers\] The observatory had been silent*
- **在哪停** *\[pause\] Then, just before dawn*
- **怎麼收** *\[warmly\] Someone, somewhere*

```text
[whispers] The observatory had been silent for a hundred years. [pause] Then, just before dawn, one golden light appeared among the stars. [warmly] Someone, somewhere, was finally answering.
```

## 念一段多少錢

Studio 會數你稿子的字元，生成之前先把價格給你看。

|  | Studio | API |
| --- | --- | --- |
| **Eleven v4** | 5 積分 / 500 字元 | $0.0567 每 1,000 字元 |
| **Eleven v4 Turbo** | 3 積分 / 500 字元 | $0.0264 每 1,000 字元 |
| **Eleven Flash v2.5** | 3 積分 / 500 字元 | $0.0262 每 1,000 字元 |

Studio 按積分計價；API 為美元標準價。

價格核對於 2026年12月28日，最新價格見「[模型頁](https://cuddler.ai/models/elevenlabs-v4)」。

## 什麼時候用別的

Studio 裡這幾個聲音說英語。別的活，從這裡開始。

- 要有表演的台詞：[Eleven v4](https://cuddler.ai/studio/tools/voiceover?modelId=elevenlabs-v4)
- 中文旁白：[Fish S2.1 Pro](https://cuddler.ai/studio/tools/voiceover?modelId=fish-s2.1-pro)
- 一份稿子，多種語言：[Gemini 3.8 Flash TTS](https://cuddler.ai/studio/tools/voiceover?modelId=gemini-3.8-flash-tts)
- 人聲、音樂、音效一起出：[Seed Audio 1.5](https://cuddler.ai/studio/tools/voiceover?modelId=seed-audio-1.5)

## 寫一句台詞，加一個指示

開啟 Studio 就選好了 Eleven v4，生成之前先看到價格。檔案存進你的素材庫，接著就能拿去對口型。

[在 Studio 開啟](https://cuddler.ai/studio/tools/voiceover?modelId=elevenlabs-v4) · [用 API 呼叫](https://platform.cuddler.ai/docs/audio) · [模型頁](https://cuddler.ai/models/elevenlabs-v4)
