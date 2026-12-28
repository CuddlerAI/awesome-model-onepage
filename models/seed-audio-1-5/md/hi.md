[English](en.md) · [简体中文](zh.md) · [繁體中文](zh-Hant.md) · [日本語](ja.md) · [한국어](ko.md) · [Español](es.md) · [Français](fr.md) · [Deutsch](de.md) · [Português](pt.md) · [العربية](ar.md) · [Русский](ru.md) · **हिन्दी**

[HTML](../html/hi.html)

# Seed Audio 1.5

**सीन लिखें। पूरा कमरा सुनें।**

दो लोग आख़िरी डंपलिंग पर बहस करते हैं। कड़ाही, भीड़ और पीछे का संगीत, सब उसी प्रॉम्प्ट से, उसी टेक में आए।

[Studio में खोलें](https://cuddler.ai/studio/tools/voiceover?modelId=seed-audio-1.5) · [API पर इस्तेमाल करें](https://platform.cuddler.ai/docs/audio)

[▶ चलाएँ: रात के बाज़ार में दो लोग एक डंपलिंग पर बहस करते हैं](https://cuddler.ai/lab/one-page-media/seed-audio-1-5/market.mp3) (0:10)

- `0:00` **Mia** Hey! That was the last dumpling.
- `0:03` **Leo** You were too slow.
- `0:04` **Mia** Unbelievable!
- `0:07` **Leo** Fine. Next plate is on me.

Seed Audio 1.5 का एक टेक, न कुछ जोड़ा गया, न मिक्स किया गया।

| एक टेक में | भाषाएँ | सबसे लंबा टेक | Studio में |
| --- | --- | --- | --- |
| **आवाज़ें, संगीत, इफ़ेक्ट, माहौल** | **29** | **Studio में 60 सेकंड, API पर 6 मिनट** | **हर प्लान, Free भी** |

## रेडियो नाटक के किसी पन्ने जैसी

बताएँ कि कौन बोल रहा है और उसकी आवाज़ कैसी है। फिर लिखें कि क्या होता है और कब। मॉडल सिर्फ़ वही बोलता है जो कोट में है।

- **लोग** *Mia: young adult female, bright mid-to-high voice, crisp articulation, playful and teasing.*
- **जगह** *\[Background\] A busy night market food stall: low crowd chatter, plates clattering now and then.*
- **संगीत** *\[Music\] A mellow lo-fi hip-hop beat with a soft kick and a warm electric piano loop*
- **एक इफ़ेक्ट** *\[Sound Effect\] Oil hisses loudly in a hot wok*
- **एक डायलॉग, और उसका अंदाज़** *Mia (a short gasp of surprise, then she bursts out laughing): "Unbelievable!"*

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

## हर साउंड का समय लिखें

ऊपर वह है जो हमने लिखा। नीचे वह है जो मिला। पहला डायलॉग 1.5 सेकंड पर माँगा गया था और 1.54 पर शुरू होता है; इंजन 5.2 पर माँगे गए थे और करीब 5.8 पर आते हैं।

- **आवाज़ें** `0:01–0:02` *Engines green.*, `0:02–0:05` *Launch in three, two, one.*, `0:06–0:07` *Godspeed, Aurora.*
- **इफ़ेक्ट** `0:00–0:01` *Two crisp switch clicks, then a rising power-up whine.*, `0:05–0:09` *A deep, rumbling roar of engines igniting*
- **संगीत** `0:05–0:09` *A soaring orchestral score with brass and strings enters and swells.*

[▶ चलाएँ: एक स्पेसशिप का काउंटडाउन होता है और वह उड़ान भरता है](https://cuddler.ai/lab/one-page-media/seed-audio-1-5/liftoff.mp3) (0:09)

हर लाइन को बोले जाने का पूरा समय दें। हमारे पहले वर्शन में काउंटडाउन 1.8 सेकंड में ठूँसा गया था, और वह दो सेकंड आगे निकल गया।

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

## एक हँसी, एक आह और एक झिझक

तीन किरदार, हर एक के हिस्से एक। निर्देश ब्रैकेट में आता है, डायलॉग से ठीक पहले।

[▶ चलाएँ: सराय का मालिक, एक ठग और एक जादूगर एक ही मेज़ पर बैठते हैं](https://cuddler.ai/lab/one-page-media/seed-audio-1-5/tavern.mp3) (0:10)

- `0:00` (hearty laughter first, then booming): "One table left. You two will have to share."<br>सराय का मालिक पहला शब्द बोलने से पहले एक सेकंड से ज़्यादा हँसता है।
- `0:04` (a soft sigh before speaking, dry and amused): "I don't share. I negotiate."<br>ठग पहले आह भरता है।
- `0:07` (nervous, a hesitant pause after the first word): "I... can pay in spells?"<br>जादूगर एक शब्द बोलता है, फिर एक सेकंड रुकता है।

## एक लाइन, छह लोग, छह भाषाएँ

“आख़िरी वाला मेरा है।” हर लाइन के आगे भाषा का नाम लिखें, और हर लाइन पर बोलने वाला बदलता जाता है।

[▶ चलाएँ: छह लोग एक ही लाइन छह भाषाओं में बोलते हैं](https://cuddler.ai/lab/one-page-media/seed-audio-1-5/languages.mp3) (0:10)

- `0:00` The last one is mine!
- `0:01` 最後の一個は私の！
- `0:03` ¡El último es mío!
- `0:05` Le dernier est pour moi !
- `0:06` 마지막 하나는 내 거야!
- `0:08` Der letzte gehört mir!

## एक सीन की कीमत

Studio में 60 सेकंड तक के टेक की एक ही कीमत है। API पर हर बने सेकंड की कीमत लगती है।

|  | Studio | API |
| --- | --- | --- |
| **Seed Audio 1.5** | 20 क्रेडिट प्रति टेक | $0.225 ऑडियो के प्रति मिनट |

Studio की कीमत क्रेडिट में है और API की सामान्य कीमत अमेरिकी डॉलर में।

कीमतें 28 दिसंबर 2026 की हैं। मौजूदा कीमतें: [cuddler.ai/models](https://cuddler.ai/models)

## जब कमरा भी मायने रखे, तब इसे चुनें

बाकी कामों पर दूसरे मॉडल जँचते हैं।

- लोगों, जगह और संगीत वाला सीन: [Seed Audio 1.5](https://cuddler.ai/studio/tools/voiceover?modelId=seed-audio-1.5)
- एक साफ़ आवाज़, जिसे अपने एडिट में लगाएँ: [Eleven v4](https://cuddler.ai/studio/tools/voiceover?modelId=elevenlabs-v4)
- चीनी नैरेटर: [Fish S2.1 Pro](https://cuddler.ai/studio/tools/voiceover?modelId=fish-s2.1-pro)
- हर टेक में वही आवाज़: [Gemini 3.8 Flash TTS](https://cuddler.ai/studio/tools/voiceover?modelId=gemini-3.8-flash-tts)

## दस सेकंड लिखें

दो लोग, एक जगह, एक साउंड। Studio खुलते ही Seed Audio 1.5 चुना मिलता है और बनाने से पहले कीमत दिखती है।

[Studio में खोलें](https://cuddler.ai/studio/tools/voiceover?modelId=seed-audio-1.5) · [API पर इस्तेमाल करें](https://platform.cuddler.ai/docs/audio)
