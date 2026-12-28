[English](en.md) · [简体中文](zh.md) · [繁體中文](zh-Hant.md) · [日本語](ja.md) · [한국어](ko.md) · [Español](es.md) · **Français** · [Deutsch](de.md) · [Português](pt.md) · [العربية](ar.md) · [Русский](ru.md) · [हिन्दी](hi.md)

[HTML](../html/fr.html)

# Seed Audio 1.5

**Écrivez une scène. Entendez tout le décor.**

Deux personnes se disputent le dernier ravioli. Le wok, la foule et la musique derrière viennent du même prompt, dans la même prise.

[Ouvrir dans Studio](https://cuddler.ai/studio/tools/voiceover?modelId=seed-audio-1.5) · [Utiliser l’API](https://platform.cuddler.ai/docs/audio)

[▶ Lire: Deux personnes se disputent un ravioli sur un marché de nuit](https://cuddler.ai/lab/one-page-media/seed-audio-1-5/market.mp3) (0:10)

- `0:00` **Mia** Hey! That was the last dumpling.
- `0:03` **Leo** You were too slow.
- `0:04` **Mia** Unbelievable!
- `0:07` **Leo** Fine. Next plate is on me.

Une prise de Seed Audio 1.5, sans ajout ni mixage.

| En une prise | Langues | Prise la plus longue | Dans Studio |
| --- | --- | --- | --- |
| **Voix, musique, effets, ambiance** | **29** | **60 secondes dans Studio, 6 minutes via l’API** | **Toutes les offres, Free comprise** |

## On dirait une page de fiction radio

Dites qui parle et avec quelle voix. Puis énumérez ce qui se passe, et quand. Le modèle ne prononce que ce qui est entre guillemets.

- **Les personnes** *Mia: young adult female, bright mid-to-high voice, crisp articulation, playful and teasing.*
- **Le lieu** *\[Background\] A busy night market food stall: low crowd chatter, plates clattering now and then.*
- **La musique** *\[Music\] A mellow lo-fi hip-hop beat with a soft kick and a warm electric piano loop*
- **Un effet** *\[Sound Effect\] Oil hisses loudly in a hot wok*
- **Une réplique et son jeu** *Mia (a short gasp of surprise, then she bursts out laughing): "Unbelievable!"*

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

## Un minutage pour chaque son

Au-dessus, ce que nous avons écrit. En dessous, ce qui est revenu. La première réplique était demandée à 1,5 seconde et commence à 1,54 ; les moteurs, demandés à 5,2, arrivent vers 5,8.

- **Voix** `0:01–0:02` *Engines green.*, `0:02–0:05` *Launch in three, two, one.*, `0:06–0:07` *Godspeed, Aurora.*
- **Effets** `0:00–0:01` *Two crisp switch clicks, then a rising power-up whine.*, `0:05–0:09` *A deep, rumbling roar of engines igniting*
- **Musique** `0:05–0:09` *A soaring orchestral score with brass and strings enters and swells.*

[▶ Lire: Un vaisseau spatial fait le compte à rebours et décolle](https://cuddler.ai/lab/one-page-media/seed-audio-1-5/liftoff.mp3) (0:09)

Laissez à chaque réplique le temps d’être dite. Notre première version serrait le compte à rebours dans 1,8 seconde, et il a débordé de deux secondes.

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

## Un rire, un soupir et une hésitation

Trois personnages, un pour chacun. L’indication se met entre parenthèses, juste avant la réplique.

[▶ Lire: Un aubergiste, un roublard et un mage partagent une table](https://cuddler.ai/lab/one-page-media/seed-audio-1-5/tavern.mp3) (0:10)

- `0:00` (hearty laughter first, then booming): "One table left. You two will have to share."<br>L’aubergiste rit plus d’une seconde avant le premier mot.
- `0:04` (a soft sigh before speaking, dry and amused): "I don't share. I negotiate."<br>Le roublard soupire d’abord.
- `0:07` (nervous, a hesitant pause after the first word): "I... can pay in spells?"<br>Le mage dit un mot, puis s’arrête une seconde.

## Une réplique, six personnes, six langues

« Le dernier est à moi ». Nommez la langue devant chaque réplique, et le modèle change de voix au fur et à mesure.

[▶ Lire: Six personnes disent la même réplique en six langues](https://cuddler.ai/lab/one-page-media/seed-audio-1-5/languages.mp3) (0:10)

- `0:00` The last one is mine!
- `0:01` 最後の一個は私の！
- `0:03` ¡El último es mío!
- `0:05` Le dernier est pour moi !
- `0:06` 마지막 하나는 내 거야!
- `0:08` Der letzte gehört mir!

## Ce que coûte une scène

Studio vend une prise de 60 secondes au plus à un prix unique. L’API facture chaque seconde produite.

|  | Studio | API |
| --- | --- | --- |
| **Seed Audio 1.5** | 20 crédits par prise | $0.225 par minute d’audio |

Studio se paie en crédits. L’API affiche le prix normal en dollars.

Prix au 28 décembre 2026. Prix actuels : [cuddler.ai/models](https://cuddler.ai/models).

## Choisissez-le quand l’ambiance compte

À d’autres tâches, d’autres modèles.

- Une scène avec des gens, un lieu et de la musique: [Seed Audio 1.5](https://cuddler.ai/studio/tools/voiceover?modelId=seed-audio-1.5)
- Une seule voix, propre, à poser sous votre montage: [Eleven v4](https://cuddler.ai/studio/tools/voiceover?modelId=elevenlabs-v4)
- Une narration en chinois: [Fish S2.1 Pro](https://cuddler.ai/studio/tools/voiceover?modelId=fish-s2.1-pro)
- La même voix, prise après prise: [Gemini 3.8 Flash TTS](https://cuddler.ai/studio/tools/voiceover?modelId=gemini-3.8-flash-tts)

## Écrivez dix secondes

Deux personnes, un lieu, un son. Studio s’ouvre avec Seed Audio 1.5 déjà sélectionné et affiche le prix avant la génération.

[Ouvrir dans Studio](https://cuddler.ai/studio/tools/voiceover?modelId=seed-audio-1.5) · [Utiliser l’API](https://platform.cuddler.ai/docs/audio)
