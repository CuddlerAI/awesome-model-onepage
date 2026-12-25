[English](en.md) · [简体中文](zh.md) · [繁體中文](zh-Hant.md) · [日本語](ja.md) · [한국어](ko.md) · [Español](es.md) · [Français](fr.md) · [Deutsch](de.md) · [Português](pt.md) · [العربية](ar.md) · [Русский](ru.md) · **हिन्दी**

[HTML](../html/hi.html)

# Seedance 2.6 · तीस सेकंड, एक ही कैमरा

**ByteDance का वीडियो मॉडल**

एक कूरियर, एक चमकता पार्सल और एक टेक्स्ट प्रॉम्प्ट। Seedance 2.6 ने यह 30 सेकंड का टेक साउंड के साथ एक ही बार में बनाया। इसमें न कोई कट है, न कोई जोड़।

[Studio में खोलें](https://cuddler.ai/studio/prompt/new?modelId=seedance-2.6) · [API इस्तेमाल करें](https://platform.cuddler.ai/docs/videos)

[![30 सेकंड का एक टेक: कूरियर गैराज के रैंप से निकलकर शाम के बाज़ार से होते हुए लाइटहाउस तक पहुँचता है](../media/take.webp)](https://cuddler.ai/brand/blog/seedance26-thirty-second-take-1b48123b55.mp4)

[▶ चलाएँ](https://cuddler.ai/brand/blog/seedance26-thirty-second-take-1b48123b55.mp4)

- 0:00 **गैराज का रैंप** · राइडर के सामने, पीछे हटते हुए
- 0:04 **शाम का बाज़ार** · दुकानों के बीच से पीछे की ओर
- 0:08 **अब भी बाज़ार में** · दूर जाता है, हेडलाइट दिखती है
- 0:13 **घाट** · राइडर को आगे जाने देकर पीछे आता है
- 0:20 **लाइटहाउस** · बाइक रुकते ही बगल में सरकता है
- 0:25 **पूरा रास्ता** · पार्सल ऊपर उठता है, कैमरा दूर जाता है

| एक टेक | रिज़ॉल्यूशन | रेफ़रेंस | साउंड |
| --- | --- | --- | --- |
| 4 से 30 सेकंड | 720p और 1080p, API पर 4K भी | 30 तस्वीरें, 10 वीडियो, 10 साउंड | उसी रेंडर में बनता है |

## निर्देशन · तीन निर्देश, लिखे हुए क्रम में

हर वाक्य कैमरे को एक ही काम देता है।

[![मोटरसाइकिल पर कूरियर सुरंग से निकलकर समुद्र पर बने पुल पर आता है](../media/tunnel.webp)](https://cuddler.ai/brand/model-showcase/seedance26-tunnel-bridge-5b567d9e5b.mp4)

[▶ चलाएँ](https://cuddler.ai/brand/model-showcase/seedance26-tunnel-bridge-5b567d9e5b.mp4)

1. Chase low behind the rear wheel through a long tunnel, close enough to see water lift off the tyre while the ceiling lights streak past.<br>लंबी सुरंग में पिछले पहिये के पीछे, ज़मीन के पास से पीछा, इतने करीब कि टायर से उछलता पानी दिखे और छत की बत्तियाँ तेज़ी से गुज़रें।
2. Rise over the rider's shoulder as the tunnel mouth grows, until the road ahead fills the frame.<br>सुरंग का मुहाना बड़ा होते-होते कैमरा राइडर के कंधे के ऊपर उठता है, जब तक आगे की सड़क पूरा फ़्रेम न भर दे।
3. Open onto the sea: the walls fall away, the bridge cables fan out, gulls scatter from the rail and a golden haze lies on the water at sunrise.<br>नज़ारा समुद्र पर खुलता है: दीवारें हट जाती हैं, पुल के केबल फैल जाते हैं, रेलिंग से सीगल उड़ते हैं और सूर्योदय की सुनहरी धुंध पानी पर बिछी है।

## मूवमेंट · ऐक्शन, जिसकी एक वजह है

इस प्रॉम्प्ट में कहीं “डायनैमिक” नहीं लिखा। इसमें लिखा है कि हर चीज़ क्यों होती है: पट्टा खुलता है, इसलिए पार्सल फिसलता है, इसलिए राइडर पीछे हाथ बढ़ाता है।

[![कूरियर मोटरसाइकिल से दो भीगी छतों के बीच छलाँग लगाता है और गिरता पार्सल पकड़ता है](../media/jump.webp)](https://cuddler.ai/brand/model-showcase/seedance26-roof-jump-3f13f10402.mp4)

[▶ चलाएँ](https://cuddler.ai/brand/model-showcase/seedance26-roof-jump-3f13f10402.mp4)

| ![](../media/jump-1.webp) | ![](../media/jump-2.webp) | ![](../media/jump-3.webp) | ![](../media/jump-4.webp) | ![](../media/jump-5.webp) |
| --- | --- | --- | --- | --- |
| 1. टायर पकड़ बनाता है और बाइक किनारा छोड़ती है | 2. पट्टा खुलता है और पार्सल फिसलता है | 3. एक हाथ हैंडल पर, दूसरा पार्सल पकड़ता है | 4. दोनों पहिये सामने की छत पर उतरते हैं | 5. टायर के नीचे से पानी फूट पड़ता है |

## अभिनय और साउंड · शब्दों से पहले चेहरा बदलता है

दो लोग दो दरवाज़े खोलते हैं। दोनों जनरेट किए गए हैं और उनकी आवाज़ें भी: डायलॉग, होंठ और दरवाज़े की चरमराहट एक ही रेंडर से आए हैं।

[![पहले एक महिला, फिर एक पुरुष चमकता पार्सल लिए कूरियर के लिए दरवाज़ा खोलते हैं](../media/doors.webp)](https://cuddler.ai/brand/blog/seedance26-two-doors-5bccd395e2.mp4)

[▶ चलाएँ](https://cuddler.ai/brand/blog/seedance26-two-doors-5bccd395e2.mp4)

- **स्पेनिश** · ¡Por fin! Gracias. · “आख़िरकार! शुक्रिया।”<br>दरवाज़े पर सतर्क चेहरा। नज़र पार्सल पर जाती है, फिर मुस्कान आती है।
- **जापानी** · 間に合った。ありがとう。 · “समय पर पहुँच गया। शुक्रिया।”<br>वह पार्सल देखता है, एक पल आँखें बंद करता है और बोलने से पहले साँस छोड़ता है।

ByteDance ने बोलने के लिए 11 भाषाएँ बताई हैं। इस क्लिप की दो भाषाएँ मार्क की गई हैं।

चीनी · अंग्रेज़ी · **स्पेनिश** · इंडोनेशियाई · मलय · थाई · अरबी · पुर्तगाली · वियतनामी · **जापानी** · कोरियाई

## रेफ़रेंस · बारह तस्वीरें, हर एक का एक काम

प्रॉम्प्ट हर तस्वीर का नाम एक बार लेता है और बताता है कि वह किस लिए है।

[![कूरियर बर्फ़ीली पहाड़ी सड़क पर पत्थर की झोपड़ी के पास से गुज़रता है](../media/pass.webp)](https://cuddler.ai/brand/model-showcase/seedance26-mountain-pass-d8a647c2c6.mp4)

[▶ चलाएँ](https://cuddler.ai/brand/model-showcase/seedance26-mountain-pass-d8a647c2c6.mp4)

| ![](../media/ref-01.webp) | ![](../media/ref-02.webp) | ![](../media/ref-03.webp) | ![](../media/ref-04.webp) |
| --- | --- | --- | --- |
| 1. हेलमेट, सामने से | 2. हेलमेट, बगल से | 3. जैकेट | 4. दस्ताने |

| ![](../media/ref-05.webp) | ![](../media/ref-06.webp) | ![](../media/ref-07.webp) | ![](../media/ref-08.webp) |
| --- | --- | --- | --- |
| 5. मोटरसाइकिल, बगल से | 6. मोटरसाइकिल, पीछे से | 7. चमकता पार्सल | 8. पहाड़ |

| ![](../media/ref-09.webp) | ![](../media/ref-10.webp) | ![](../media/ref-11.webp) | ![](../media/ref-12.webp) |
| --- | --- | --- | --- |
| 9. सड़क और उसकी रेलिंग | 10. मोड़ पर पत्थर की झोपड़ी | 11. आसमान | 12. सिर्फ़ रंग |

एक क्लिप में 30 तस्वीरें, 10 वीडियो और 10 साउंड तक दिए जा सकते हैं। इसमें मार्क की गई 12 तस्वीरें इस्तेमाल हुईं।

## रिज़ॉल्यूशन और कीमत · पहले 720p पर आज़माएँ, फिर फ़ाइनल रेंडर करें

720p और 1080p Studio में, Cuddler MCP पर और Cuddler API पर मिलते हैं। 4K सिर्फ़ API पर है।

| फ़्रेम | Studio में प्लान | Studio में 5 सेकंड के क्रेडिट | API पर प्रति सेकंड कीमत |
| --- | --- | --- | --- |
| **720p** (1280 × 720) | Pro में 15 सेकंड तक, Ultra में 30 सेकंड तक | 165 | करीब $0.379 |
| **1080p** (1920 × 1080) | Ultra में 30 सेकंड तक | 405 | करीब $0.933 |
| **4K** (3840 × 2160) | Studio में नहीं | Studio में नहीं | करीब $1.516 |

API की कीमतें 16:9 और बिना रेफ़रेंस वीडियो के लिए हैं। रेफ़रेंस वीडियो जोड़ने पर Studio और API दोनों में कीमत बढ़ती है। कीमतें 25 दिसंबर 2026 की हैं। मौजूदा कीमतें: [क्लिप, प्लान और क्रेडिट](https://cuddler.ai/models/seedance-2-6)

## प्रॉम्प्ट · चार हिस्से, हमेशा इसी क्रम में

यह ऊपर वाले सुरंग के शॉट का पूरा प्रॉम्प्ट है। क्रम वही रखें, कहानी बदलें और टाइमकोड न लिखें।

1. **फ़्रेम** · अवधि, अनुपात और लुक, एक लाइन में।
2. **कौन और क्या** · व्यक्ति, कपड़े और उसके पास की चीज़।
3. **क्या होता है** · हर वाक्य में एक निर्देश, उसी क्रम में जिसमें वे होते हैं।
4. **साउंड, फिर सीमाएँ** · पहले जो सुनना है, फिर जो नहीं देखना है।

```text
6 seconds, 16:9. Photoreal, cinematic, 35mm film look, one continuous shot.

One adult courier: a full-face helmet whose mirrored visor hides the face completely, a mustard-yellow riding jacket, a softly glowing amber parcel strapped to the back, a matte-black motorcycle with no branding.

Chase low behind the rear wheel through a long tunnel, close enough to see water lift off the tyre while the ceiling lights streak past. Rise over the rider's shoulder as the tunnel mouth grows, until the road ahead fills the frame. Open onto the sea: the walls fall away, the bridge cables fan out, gulls scatter from the rail and a golden haze lies on the water at sunrise.

The engine is hard and close inside the tunnel, then lets go into wind, waves and gulls. No music, no text, no subtitles, no logos, no licence plates.
```

## कौन सा मॉडल · कब दूसरा मॉडल बेहतर रहेगा

Seedance 2.6 उस वर्शन के लिए है जिसे आप रखेंगे। उससे पहले के कामों में ये मॉडल सस्ते पड़ते हैं।

- 480p पर झटपट ड्राफ़्ट · [Seedance 2.5 Flash](https://cuddler.ai/models/seedance-2-5-flash)
- 480p प्रीव्यू, जो उसी क्लिप के 1080p में बदल सके · [Seedance 2.5](https://cuddler.ai/models/seedance-2-5)

## इसे अपने सीन पर आज़माएँ

Studio में Seedance 2.6 के लिए Pro या Ultra चाहिए। “बनाएँ” दबाने से पहले Studio कीमत दिखाता है।

[Studio में खोलें](https://cuddler.ai/studio/prompt/new?modelId=seedance-2.6) · [API इस्तेमाल करें](https://platform.cuddler.ai/docs/videos) · [गाइड पढ़ें](https://cuddler.ai/docs/seedance-2-6-guide) · [लॉन्च पोस्ट पढ़ें](https://cuddler.ai/blog/seedance-2-6-on-cuddler) · [क्लिप, प्लान और क्रेडिट](https://cuddler.ai/models/seedance-2-6)
