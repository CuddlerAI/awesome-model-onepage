[English](en.md) · [简体中文](zh.md) · [繁體中文](zh-Hant.md) · **日本語** · [한국어](ko.md) · [Español](es.md) · [Français](fr.md) · [Deutsch](de.md) · [Português](pt.md) · [العربية](ar.md) · [Русский](ru.md) · [हिन्दी](hi.md)

[HTML](../html/ja.html)

# Seed Audio 1.5

**場面を書く。部屋ごと聞こえる。**

2 人が、最後の餃子をめぐって言い争っています。中華鍋も、人混みも、その下に流れる音楽も、同じプロンプトから、同じテイクで生まれました。

[Studio で開く](https://cuddler.ai/studio/tools/voiceover?modelId=seed-audio-1.5) · [API で使う](https://platform.cuddler.ai/docs/audio)

[▶ 再生：夜市で、餃子をめぐって 2 人が言い争う](https://cuddler.ai/lab/one-page-media/seed-audio-1-5/market.mp3) (0:10)

- `0:00` **Mia** Hey! That was the last dumpling.
- `0:03` **Leo** You were too slow.
- `0:04` **Mia** Unbelievable!
- `0:07` **Leo** Fine. Next plate is on me.

Seed Audio 1.5 のワンテイク。何も足さず、ミックスもしていません。

| ワンテイクの中身 | 言語 | 最長 | Studio では |
| --- | --- | --- | --- |
| **声、音楽、効果音、環境音** | **29 言語** | **Studio は 60 秒、API は 6 分** | **無料を含むすべてのプラン** |

## まるで、ラジオドラマの 1 ページ

だれが話し、どんな声なのかを書きます。次に、何がいつ起こるかを並べます。モデルが声に出すのは、引用符の中の言葉だけです。

- **人物** *Mia: young adult female, bright mid-to-high voice, crisp articulation, playful and teasing.*
- **場所** *\[Background\] A busy night market food stall: low crowd chatter, plates clattering now and then.*
- **音楽** *\[Music\] A mellow lo-fi hip-hop beat with a soft kick and a warm electric piano loop*
- **効果音をひとつ** *\[Sound Effect\] Oil hisses loudly in a hot wok*
- **セリフと、その演じ方** *Mia (a short gasp of surprise, then she bursts out laughing): "Unbelievable!"*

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

## どの音にも、時刻をつける

上が書いたもの、下が返ってきたものです。最初のセリフは 1.5 秒と指定し、1.54 秒に始まりました。エンジンは 5.2 秒と指定し、約 5.8 秒に鳴りはじめます。

- **声** `0:01–0:02` *Engines green.*, `0:02–0:05` *Launch in three, two, one.*, `0:06–0:07` *Godspeed, Aurora.*
- **効果音** `0:00–0:01` *Two crisp switch clicks, then a rising power-up whine.*, `0:05–0:09` *A deep, rumbling roar of engines igniting*
- **音楽** `0:05–0:09` *A soaring orchestral score with brass and strings enters and swells.*

[▶ 再生：宇宙船がカウントダウンし、離陸する](https://cuddler.ai/lab/one-page-media/seed-audio-1-5/liftoff.mp3) (0:09)

どのセリフにも、言い終えるだけの時間を残してください。最初の版ではカウントダウンを 1.8 秒に詰め込み、2 秒はみ出しました。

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

## 笑い、ため息、ためらい

3 人のキャラクターに、ひとつずつ。演技の指示は、セリフのすぐ前のカッコに入れます。

[▶ 再生：宿屋の主人、盗賊、魔法使いが相席する](https://cuddler.ai/lab/one-page-media/seed-audio-1-5/tavern.mp3) (0:10)

- `0:00` (hearty laughter first, then booming): "One table left. You two will have to share."<br>宿屋の主人は、最初の言葉の前に 1 秒以上笑います。
- `0:04` (a soft sigh before speaking, dry and amused): "I don't share. I negotiate."<br>盗賊は、まずため息をつきます。
- `0:07` (nervous, a hesitant pause after the first word): "I... can pay in spells?"<br>魔法使いは 1 語だけ言って、1 秒止まります。

## ひとつのセリフを、6 人が 6 つの言語で

「最後のひとつは、わたしのもの。」それぞれの行の前に言語名を書くと、1 行ごとに話す人が変わります。

[▶ 再生：6 人が、同じセリフを 6 つの言語で言う](https://cuddler.ai/lab/one-page-media/seed-audio-1-5/languages.mp3) (0:10)

- `0:00` The last one is mine!
- `0:01` 最後の一個は私の！
- `0:03` ¡El último es mío!
- `0:05` Le dernier est pour moi !
- `0:06` 마지막 하나는 내 거야!
- `0:08` Der letzte gehört mir!

## 1 つの場面の料金

Studio では、最長 60 秒のテイクがひとつの料金です。API では、できた音声の 1 秒ごとに課金されます。

|  | Studio | API |
| --- | --- | --- |
| **Seed Audio 1.5** | 20 クレジット 1 テイクあたり | $0.225 音声 1 分あたり |

Studio はクレジット、API は米ドルの通常価格です。

料金は 2026年12月28日 時点のものです。最新の料金は「[cuddler.ai/models](https://cuddler.ai/models)」で確認できます。

## その場の音まで欲しいときに使う

ほかの用途には、ほかのモデルが向いています。

- 人と場所と音楽のある場面：[Seed Audio 1.5](https://cuddler.ai/studio/tools/voiceover?modelId=seed-audio-1.5)
- 自分の編集に重ねる、声だけの録音：[Eleven v4](https://cuddler.ai/studio/tools/voiceover?modelId=elevenlabs-v4)
- 中国語のナレーター：[Fish S2.1 Pro](https://cuddler.ai/studio/tools/voiceover?modelId=fish-s2.1-pro)
- どのテイクでも同じ声：[Gemini 3.8 Flash TTS](https://cuddler.ai/studio/tools/voiceover?modelId=gemini-3.8-flash-tts)

## まず、10 秒書く

2 人、場所ひとつ、音ひとつ。Studio を開くと Seed Audio 1.5 が選ばれていて、生成する前に料金を確認できます。

[Studio で開く](https://cuddler.ai/studio/tools/voiceover?modelId=seed-audio-1.5) · [API で使う](https://platform.cuddler.ai/docs/audio)
