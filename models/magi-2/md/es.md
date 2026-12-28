[English](en.md) · [简体中文](zh.md) · [繁體中文](zh-Hant.md) · [日本語](ja.md) · [한국어](ko.md) · **Español** · [Français](fr.md) · [Deutsch](de.md) · [Português](pt.md) · [العربية](ar.md) · [Русский](ru.md) · [हिन्दी](hi.md)

[HTML](../html/es.html)

# MAGI-2

**Treinta segundos y nadie dice «corten».**

MAGI-2 hace una toma de 4 a 30 segundos a 1080p. Las voces, el ambiente y la imagen salen del mismo render.

[Abrir en Studio](https://cuddler.ai/studio?agent=idea&model=magi-2) · [Usar en la API](https://platform.cuddler.ai/docs/videos) · [Página del modelo](https://cuddler.ai/models/magi-2)

[![En una sola toma, una mujer con impermeable amarillo entra en un mercado nocturno, recibe un tazón de fideos, los prueba y habla a la cámara](../media/walk-poster.webp)](https://cuddler.ai/lab/one-page-media/magi-2/walk.mp4)

[▶ Reproducir](https://cuddler.ai/lab/one-page-media/magi-2/walk.mp4)

Una toma de 30 segundos hecha con MAGI-2, con su propio sonido. Activa el sonido: hablan en 0:10.

| Una toma | Tamaño | Parte de | Sonido |
| --- | --- | --- | --- |
| **De 4 a 30 segundos** | **1080p, seis formatos** | **Texto, primer fotograma, o primero y último** | **Diálogo, efectos y música en el render** |

## Cuatro tiempos en el prompt, cuatro en la toma.

El prompt le da algo que hacer a cada tramo de segundos. La toma sigue el orden; el bocado y la última frase caen cerca de donde se pidieron.

[![En una sola toma, una mujer con impermeable amarillo entra en un mercado nocturno, recibe un tazón de fideos, los prueba y habla a la cámara](../media/walk-poster.webp)](https://cuddler.ai/lab/one-page-media/magi-2/walk.mp4)

[▶ Reproducir](https://cuddler.ai/lab/one-page-media/magi-2/walk.mp4)

- `0:00` *The camera follows close behind a young woman in a yellow raincoat as she walks into the market* Pedido desde 0:00.
- `0:07` *The cook slides a bowl across the counter* Pedido desde 0:06. Él habla en 0:10.
- `0:14` *The camera arcs around to her face as she takes the first bite* Pedido desde 0:14. El mismo plano ya ha dado la vuelta hasta quedar de frente.
- `0:21` *She turns, looks straight into the lens, lifts the bowl a little* Pedido desde 0:22. «You should try this».
- `0:26` *The camera slowly pulls back and rises to show the whole glowing street* Hacia arriba, por encima de los techos de los puestos.

## Pon la frase entre comillas. Alguien la dice.

El bulldog empezó como una imagen fija; la chica se escribió desde cero.

[![Un bulldog con traje gris le habla a un osito con gorro de chef durante la cena](../media/dinner-poster.webp)](https://cuddler.ai/lab/one-page-media/magi-2/dinner.mp4)

[▶ Reproducir](https://cuddler.ai/lab/one-page-media/magi-2/dinner.mp4)

- `0:01` Inglés: **My compliments to the chef.** Mis felicitaciones al chef. El prompt pedía «a deep, dry voice». Primero termina de masticar.

[![En estilo anime, una chica de pelo plateado y bufanda roja se gira y habla en el andén de una estación](../media/platform-poster.webp)](https://cuddler.ai/lab/one-page-media/magi-2/platform.mp4)

[▶ Reproducir](https://cuddler.ai/lab/one-page-media/magi-2/platform.mp4)

- `0:04` Inglés: **You’re late. I saved you a seat.** Llegas tarde. Te guardé un asiento. Estilo dibujado a mano, vertical, 10 segundos. Pasa el tren, ella se gira y las puertas se abren cuando ya ha hablado.

## Esta es la calle. Este es el reloj. Llega hasta él.

Dos imágenes que no comparten nada y cinco segundos para unirlas. La cámara llega sola hasta el escaparate; el cruce, hacia la mitad, es un fundido suave.

| ![La fachada verde azulada de una tienda y una bicicleta roja en una calle adoquinada y mojada](https://platform.cuddler.ai/explore/showcases-2026-10-16/vidu-q4-preview-9125f6f534/input.jpg) | ![Un reloj de bolsillo dorado, abierto, con un observatorio diminuto dentro](https://platform.cuddler.ai/explore/showcases-2026-10-17/runway-gen4-turbo-4f160be619/input.jpg) |
| --- | --- |
| Primer fotograma | Último fotograma |

[![La vista va de una calle lluviosa, a través de un escaparate, hasta un reloj de bolsillo sobre un escritorio](../media/window-poster.webp)](https://cuddler.ai/lab/one-page-media/magi-2/window.mp4)

[▶ Reproducir](https://cuddler.ai/lab/one-page-media/magi-2/window.mp4)

Lo que salió, con una lluvia que se va apagando hasta ser un tictac.

## Paga por segundo, hasta treinta.

Hay un solo tamaño, 1080p, así que lo único que mueve el precio es la duración.

|  | 4 segundos | 5 segundos | 10 segundos | 15 segundos | 20 segundos | 25 segundos | 30 segundos |
| --- | --- | --- | --- | --- | --- | --- | --- |
| **1080p** | 44 créditos | 55 créditos | 110 créditos | 165 créditos | 220 créditos | 275 créditos | 330 créditos |

Los créditos son los de un clip en Studio, con el sonido incluido. Pro llega a 15 segundos; los clips más largos son de Ultra.

| Tamaño | Planes | Studio, clip de 5 segundos | API, por segundo |
| --- | --- | --- | --- |
| 1080p | Pro, Ultra | 55 créditos | $0.12 |

Studio se paga en créditos. La API muestra precios normales en dólares.

`21:9` `16:9` `4:3` `1:1` `3:4` `9:16`

Los seis, a 1080p.

Precios a 28 de diciembre de 2026. Precios actuales: [Página del modelo](https://cuddler.ai/models/magi-2).

## Escríbelo como un plan de rodaje.

Este es el prompt completo de la toma de 30 segundos: la regla, cuatro tramos de tiempo y luego el sonido.

- **La regla y el lugar** *One continuous 30-second shot, single take, no cuts. A night market street just after rain, neon signs reflected in puddles, photorealistic.*
- **Entra** *0:00-0:06 - The camera follows close behind a young woman in a yellow raincoat as she walks into the market; steam rises from food stalls on both sides.*
- **Habla** *0:06-0:14 - She stops at a noodle stall. The cook slides a bowl across the counter and says: "Extra spicy, like always." She laughs and answers: "You remember."*
- **Prueba** *0:14-0:22 - The camera arcs around to her face as she takes the first bite and her eyes widen; a paper lantern sways above her.*
- **Lo dice y se va** *0:22-0:30 - She turns, looks straight into the lens, lifts the bowl a little and says: "You should try this." The camera slowly pulls back and rises to show the whole glowing street.*
- **Lo que se oye** *Sound: sizzling woks, crowd murmur, water dripping from awnings, their voices, soft distant music.*

```text
One continuous 30-second shot, single take, no cuts. A night market street just after rain, neon signs reflected in puddles, photorealistic.
0:00-0:06 - The camera follows close behind a young woman in a yellow raincoat as she walks into the market; steam rises from food stalls on both sides.
0:06-0:14 - She stops at a noodle stall. The cook slides a bowl across the counter and says: "Extra spicy, like always." She laughs and answers: "You remember."
0:14-0:22 - The camera arcs around to her face as she takes the first bite and her eyes widen; a paper lantern sways above her.
0:22-0:30 - She turns, looks straight into the lens, lifts the bowl a little and says: "You should try this." The camera slowly pulls back and rises to show the whole glowing street.
Sound: sizzling woks, crowd murmur, water dripping from awnings, their voices, soft distant music.
```

## Cuándo elegir otro.

MAGI-2 es para una toma larga con gente que habla.

- Un conjunto de imágenes de referencia para una cara o un producto: [Seedance 2.6](https://cuddler.ai/models/seedance-2-6)
- Borradores rápidos en un tamaño menor: [Kling 4.0 Flash](https://cuddler.ai/models/kling-4-0-flash)
- Clips de hasta 15 segundos desde el plan Plus: [Seedance 2.0](https://cuddler.ai/models/seedance-2-0)

## Tienes treinta segundos. ¿Quién habla primero?

Studio se abre con MAGI-2 elegido y muestra el precio antes de generar.

[Abrir en Studio](https://cuddler.ai/studio?agent=idea&model=magi-2) · [Usar en la API](https://platform.cuddler.ai/docs/videos) · [Página del modelo](https://cuddler.ai/models/magi-2)
