[English](en.md) · **简体中文** · [繁體中文](zh-Hant.md) · [日本語](ja.md) · [한국어](ko.md) · [Español](es.md) · [Français](fr.md) · [Deutsch](de.md) · [Português](pt.md) · [العربية](ar.md) · [Русский](ru.md) · [हिन्दी](hi.md)

[HTML](../html/zh.html)

# Seed Audio 1.5

**写一场戏，听见整个房间。**

两个人为最后一个饺子拌嘴。锅声、人声，还有底下的音乐，都出自同一段 prompt、同一条录音。

[在 Studio 打开](https://cuddler.ai/studio/tools/voiceover?modelId=seed-audio-1.5) · [用 API 调用](https://platform.cuddler.ai/docs/audio)

[▶ 播放：夜市里，两个人为一个饺子拌嘴](https://cuddler.ai/lab/one-page-media/seed-audio-1-5/market.mp3) (0:10)

- `0:00` **Mia** Hey! That was the last dumpling.
- `0:03` **Leo** You were too slow.
- `0:04` **Mia** Unbelievable!
- `0:07` **Leo** Fine. Next plate is on me.

Seed Audio 1.5 一次出来的录音，没有加东西，也没有再混音。

| 一条里有 | 语言 | 最长 | Studio |
| --- | --- | --- | --- |
| **人声、音乐、音效、环境声** | **29 种** | **Studio 60 秒，API 6 分钟** | **所有套餐，含免费** |

## 写法就像一页广播剧

先写谁在说话、声音什么样，再写几秒发生什么。它只念引号里的话。

- **人物** *Mia: young adult female, bright mid-to-high voice, crisp articulation, playful and teasing.*
- **环境** *\[Background\] A busy night market food stall: low crowd chatter, plates clattering now and then.*
- **音乐** *\[Music\] A mellow lo-fi hip-hop beat with a soft kick and a warm electric piano loop*
- **一个音效** *\[Sound Effect\] Oil hisses loudly in a hot wok*
- **一句台词，加上演法** *Mia (a short gasp of surprise, then she bursts out laughing): "Unbelievable!"*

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

## 给每个声音写上时间

上面是我们写的，下面是它做的。第一句写在 1.5 秒，实际 1.54 秒开口；引擎写在 5.2 秒，大约 5.8 秒才响。

- **人声** `0:01–0:02` *Engines green.*, `0:02–0:05` *Launch in three, two, one.*, `0:06–0:07` *Godspeed, Aurora.*
- **音效** `0:00–0:01` *Two crisp switch clicks, then a rising power-up whine.*, `0:05–0:09` *A deep, rumbling roar of engines igniting*
- **音乐** `0:05–0:09` *A soaring orchestral score with brass and strings enters and swells.*

[▶ 播放：飞船倒计时，然后点火](https://cuddler.ai/lab/one-page-media/seed-audio-1-5/liftoff.mp3) (0:09)

给每句话留够时间。我们第一版把倒计时塞进 1.8 秒，结果念超了两秒。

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

## 一声笑、一声叹气、一次犹豫

三个角色，一人一个。演法写在台词前面的括号里。

[▶ 播放：店主、盗贼和法师拼一张桌](https://cuddler.ai/lab/one-page-media/seed-audio-1-5/tavern.mp3) (0:10)

- `0:00` (hearty laughter first, then booming): "One table left. You two will have to share."<br>店主先笑了一秒多，才开口。
- `0:04` (a soft sigh before speaking, dry and amused): "I don't share. I negotiate."<br>盗贼先叹一口气。
- `0:07` (nervous, a hesitant pause after the first word): "I... can pay in spells?"<br>法师说了一个字，停了一秒。

## 同一句话，六个人，六种语言

“最后一个是我的。”在每句前面写明语言，它就会一句换一个人。

[▶ 播放：六个人用六种语言说同一句话](https://cuddler.ai/lab/one-page-media/seed-audio-1-5/languages.mp3) (0:10)

- `0:00` The last one is mine!
- `0:01` 最後の一個は私の！
- `0:03` ¡El último es mío!
- `0:05` Le dernier est pour moi !
- `0:06` 마지막 하나는 내 거야!
- `0:08` Der letzte gehört mir!

## 一场戏多少钱

Studio 一条最长 60 秒，一个价。API 做几秒，收几秒的钱。

|  | Studio | API |
| --- | --- | --- |
| **Seed Audio 1.5** | 20 积分 / 条 | $0.225 每分钟音频 |

Studio 按积分计价；API 是美元标准价。

价格核对于 2026年12月28日，最新价格见「[cuddler.ai/models](https://cuddler.ai/models)」。

## 房间也要出声的时候，用它

别的活，交给别的模型。

- 有人物、有地点、有音乐的一场戏：[Seed Audio 1.5](https://cuddler.ai/studio/tools/voiceover?modelId=seed-audio-1.5)
- 只要一个干净的人声，放进自己的片子：[Eleven v4](https://cuddler.ai/studio/tools/voiceover?modelId=elevenlabs-v4)
- 中文旁白：[Fish S2.1 Pro](https://cuddler.ai/studio/tools/voiceover?modelId=fish-s2.1-pro)
- 每一条都要同一个声音：[Gemini 3.8 Flash TTS](https://cuddler.ai/studio/tools/voiceover?modelId=gemini-3.8-flash-tts)

## 先写十秒

两个人，一个地方，一种声音。打开 Studio 就选好了 Seed Audio 1.5，生成之前先看到价格。

[在 Studio 打开](https://cuddler.ai/studio/tools/voiceover?modelId=seed-audio-1.5) · [用 API 调用](https://platform.cuddler.ai/docs/audio)
