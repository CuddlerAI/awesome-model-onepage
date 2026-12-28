<div dir="rtl">

[English](en.md) · [简体中文](zh.md) · [繁體中文](zh-Hant.md) · [日本語](ja.md) · [한국어](ko.md) · [Español](es.md) · [Français](fr.md) · [Deutsch](de.md) · [Português](pt.md) · **العربية** · [Русский](ru.md) · [हिन्दी](hi.md)

[HTML](../html/ar.html)

# Eleven v4

**ما بين الأقواس للممثل.**

اكتب النص، وضع التوجيه بين قوسين مربعين. يؤدي Eleven v4 التوجيه ويقرأ الباقي.

[افتح في Studio](https://cuddler.ai/studio/tools/voiceover?modelId=elevenlabs-v4) · [استخدمه عبر API](https://platform.cuddler.ai/docs/audio) · [صفحة النموذج](https://cuddler.ai/models/elevenlabs-v4)

[▶ تشغيل: قصة قصيرة عن مرصد، تُروى همسًا ثم بصوت عادي](https://platform.cuddler.ai/explore/showcases-2026-10-11/elevenlabs-v4-e409463c51/sample.mp3) (0:13)

- `0:00` \[whispers\] The observatory had been silent for a hundred years.
- `0:03` \[pause\] Then, just before dawn, one golden light appeared among the stars.
- `0:09` \[warmly\] Someone, somewhere, was finally answering.

صُنع على Cuddler بنموذج Eleven v4 من هذه الكلمات بحرفها، مع الأقواس.

| التسجيل الواحد | الأصوات في Studio | المحادثات | في Studio |
| --- | --- | --- | --- |
| **حتى 2,000 حرف** | **Rachel وAdam وBella** | **عبر API: حتى 10 أصوات** | **كل الخطط، ومنها Free** |

## يمكنك أن ترى الهمس

انظر إلى الموجة. السطر الأول أخفض من البقية: قِسناه فكان أقل بنحو أربعة ديسيبل من السطر التالي. ثم نصف ثانية من لا شيء، حيث يطلب النص وقفة.

[▶ تشغيل: قصة قصيرة عن مرصد، تُروى همسًا ثم بصوت عادي](https://platform.cuddler.ai/explore/showcases-2026-10-11/elevenlabs-v4-e409463c51/sample.mp3) (0:13)

- `0:00` \[whispers\] The observatory had been silent for a hundred years.<br>أهدأ، وفيه نفَس أكثر.
- `0:03` \[pause\]<br>صمت مدته 0.6 ثانية.
- `0:04` Then, just before dawn, one golden light appeared among the stars.<br>عودة إلى الصوت الكامل، ولا شيء بين الأقواس.
- `0:09` \[warmly\] Someone, somewhere, was finally answering.<br>التوجيه الأخير، للسطر الأخير.

## ثلاثة مقاسات من عائلة واحدة

نموذج v4 هو الذي يمثّل، وهو الأعلى سعرًا. أما v4 Turbo وFlash v2.5 فأقل تكلفة، ويقبلان عبر API نصوصًا حتى 10,000 حرف.

- **Eleven v4** حين تحتاج القراءة إلى تمثيل. [▶ تشغيل](https://platform.cuddler.ai/explore/showcases-2026-10-11/elevenlabs-v4-e409463c51/sample.mp3)
- **Eleven v4 Turbo** قصة تُروى كما هي. والصوت هنا هو Daniel، من API. [▶ تشغيل](https://platform.cuddler.ai/explore/showcases-2026-10-16/elevenlabs-v4-turbo-245bbb5ae7/sample.mp3)
- **Eleven Flash v2.5** إعلان، أو تحية، أو جملة في تطبيق. [▶ تشغيل](https://platform.cuddler.ai/explore/showcases-2026-10-11/elevenlabs-flash-v2.5-b55474b3c7/sample.mp3)

## توجيهات قصيرة، بجانب السطر الذي تخصّه

انسخ هذا النص وغيّر الكلمات. واترك الأقواس في مكانها.

- **كيف تُقال** *\[whispers\] The observatory had been silent*
- **أين يتوقف** *\[pause\] Then, just before dawn*
- **كيف ينتهي** *\[warmly\] Someone, somewhere*

<div dir="ltr">

```text
[whispers] The observatory had been silent for a hundred years. [pause] Then, just before dawn, one golden light appeared among the stars. [warmly] Someone, somewhere, was finally answering.
```

</div>

## كم تكلّف القراءة

يعدّ Studio حروف نصك ويعرض الرقم قبل الإنشاء.

|  | Studio | API |
| --- | --- | --- |
| **Eleven v4** | 5 رصيد لكل 500 حرف | $0.0567 لكل 1,000 حرف |
| **Eleven v4 Turbo** | 3 رصيد لكل 500 حرف | $0.0264 لكل 1,000 حرف |
| **Eleven Flash v2.5** | 3 رصيد لكل 500 حرف | $0.0262 لكل 1,000 حرف |

أسعار Studio بالرصيد، وأسعار API هي الأسعار المعتادة بالدولار الأمريكي.

الأسعار بتاريخ 28 ديسمبر 2026. الأسعار الحالية: [صفحة النموذج](https://cuddler.ai/models/elevenlabs-v4).

## متى تختار شيئًا آخر

الأصوات في Studio تتكلم الإنجليزية. وللمهام الأخرى، ابدأ من هنا.

- جملة تحتاج إلى تمثيل: [Eleven v4](https://cuddler.ai/studio/tools/voiceover?modelId=elevenlabs-v4)
- راوٍ بالصينية: [Fish S2.1 Pro](https://cuddler.ai/studio/tools/voiceover?modelId=fish-s2.1-pro)
- نص واحد بلغات كثيرة: [Gemini 3.8 Flash TTS](https://cuddler.ai/studio/tools/voiceover?modelId=gemini-3.8-flash-tts)
- كلام وموسيقى ومؤثرات في تسجيل واحد: [Seed Audio 1.5](https://cuddler.ai/studio/tools/voiceover?modelId=seed-audio-1.5)

## اكتب سطرًا واحدًا وتوجيهًا واحدًا

ستجد Eleven v4 محددًا حين تفتح Studio، ويظهر السعر قبل الإنشاء. ويُحفظ الملف في مكتبتك، جاهزًا لمزامنة الشفاه.

[افتح في Studio](https://cuddler.ai/studio/tools/voiceover?modelId=elevenlabs-v4) · [استخدمه عبر API](https://platform.cuddler.ai/docs/audio) · [صفحة النموذج](https://cuddler.ai/models/elevenlabs-v4)

</div>
