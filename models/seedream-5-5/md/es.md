[English](en.md) · [简体中文](zh.md) · [繁體中文](zh-Hant.md) · [日本語](ja.md) · [한국어](ko.md) · **Español** · [Français](fr.md) · [Deutsch](de.md) · [Português](pt.md) · [العربية](ar.md) · [Русский](ru.md) · [हिन्दी](hi.md)

[HTML](../html/es.html)

# Seedream 5.5

**Cambia una cosa. La calle se queda.**

Seedream 5.5 crea y edita imágenes a 2K. Di qué debe cambiar y qué debe quedarse, y sigue trabajando desde ahí.

[Abrir en Studio](https://cuddler.ai/studio?tab=image&imageModel=seedream-5.5) · [Usar en la API](https://platform.cuddler.ai/docs/images) · [Página del modelo](https://cuddler.ai/models/seedream-5-5)

![Una mujer con abrigo color camel pasa junto a la verja de un parque; su bufanda es amarillo mostaza](https://asset.cuddler.ai/lab/ad-library/v1/57e53a121684d900ae393d02f88e0d3f058fd16840dd2d1535ee839f4a0acf99.jpg)

![La misma calle y el mismo paso; el abrigo es gris carbón y la bufanda, roja](https://asset.cuddler.ai/lab/ad-library/v1/5766f223967dd4ab192073d9d88983ff2868cbdfeb65b99e3026bff12e430ee3.jpg)

![La misma calle y el mismo paso; un bolso marrón claro le cuelga al costado](https://asset.cuddler.ai/lab/ad-library/v1/de55b9cd62fd391ec08d358e13d0ec59eeedf2aba26f67dd2a57cbbe1e51e761.jpg)

Una imagen original, tres ediciones: la bufanda, el abrigo, un bolso. Hecho con Seedream 5.5 en Cuddler.

| Tamaño en Studio | Imágenes de referencia | Fondo | Planes |
| --- | --- | --- | --- |
| **2K** | **Hasta 9** | **Completo o PNG transparente** | **Pro y Ultra** |

## Nombra el cambio. Luego, lo que se queda.

El sofá era lo único que el prompt pedía cambiar. La mesa, la lámpara y la luz del suelo estaban en la lista de lo que debía quedarse.

| Original | Editada |
| --- | --- |
| ![Una sala de estar clara con un sofá gris](../media/sofa-before.webp) | ![La misma sala con un sofá de terciopelo verde oscuro](../media/sofa-after.webp) |

- **El único cambio** *Change only the sofa fabric to dark green velvet, keeping the sofa's shape and size.*
- **Lo que se queda** *Keep the room layout, the coffee table and vase, the floor lamp, the rug, the walls and the daylight exactly as in image 1.*
- **El encuadre** *Keep the framing, the camera angle, the lighting and every detail not named above exactly as in image 1.*

```text
Use image 1 as the picture to edit. Change only the sofa fabric to dark green velvet, keeping the sofa's shape and size. Keep the room layout, the coffee table and vase, the floor lamp, the rug, the walls and the daylight exactly as in image 1. Keep the framing, the camera angle, the lighting and every detail not named above exactly as in image 1. No text, no logos, no watermark.
```

## Cordones rojos. Un croissant. Una pared más cálida.

Cada una de estas empezó con una imagen terminada y una línea sobre la única cosa que cambiar.

**De cordones blancos a rojos**

![Una zapatilla deportiva blanca con cordones rojos sobre un pedestal redondo](https://asset.cuddler.ai/lab/ad-library/v1/63d4645a2b9245769cbe01442b68ebaaea591359c32897fba9ce7514210ac651.jpg)

> Use image 1 as the picture to edit. Change only the laces: make them bright red. Keep the rest of the sneaker, the plinth, the cobalt-blue background, the light and the shadow exactly as in image 1. Keep the framing, the camera angle, the lighting and every detail not named above exactly as in image 1. No text, no logos, no watermark.

**Un croissant se suma al café**

![Una taza de latte sobre mármol con un croissant al lado](https://asset.cuddler.ai/lab/ad-library/v1/de5128a8752c27bcd89143f2be4449ce7d505baf6cc34634d7807e69a13b807f.jpg)

> Use image 1 as the picture to edit. Add one thing only: a golden croissant on a small plain white plate on the table to the right of the cup. Keep the cup, the saucer, the latte art, the spoon, the marble table and the blurred café behind exactly as in image 1. Keep the framing, the camera angle, the lighting and every detail not named above exactly as in image 1. No text, no logos, no watermark.

**De pared blanca a terracota**

![Un sofá gris delante de una pared terracota](https://asset.cuddler.ai/lab/ad-library/v1/0131ebac1b2fd28c243f59595320a6208d2514cec5777a7191468dafe483c37d.jpg)

> Use image 1 as the picture to edit. Change only the colour of the wall behind the sofa to a warm terracotta. Keep the sofa, the coffee table and vase, the floor lamp, the rug, the window and the daylight exactly as in image 1. Keep the framing, the camera angle, the lighting and every detail not named above exactly as in image 1. No text, no logos, no watermark.

**De lámpara de papel a una de latón**

![Una lámpara de arco de latón sobre un sofá gris](https://asset.cuddler.ai/lab/ad-library/v1/b140791f1aaa879f3adcc72859a535458c938876473bab3502075205142198c6.jpg)

> Use image 1 as the picture to edit. Replace only the white paper floor lamp with a tall brushed-brass arc floor lamp standing in the same spot. Keep the sofa, the coffee table and vase, the rug, the walls, the window and the daylight exactly as in image 1. Keep the framing, the camera angle, the lighting and every detail not named above exactly as in image 1. No text, no logos, no watermark.

**De mesa de mármol a nogal**

![Una taza de latte sobre una mesa de nogal oscuro](https://asset.cuddler.ai/lab/ad-library/v1/273248bdda14d54869d5adcf543602d0d4368592c6c3c34d367f3d36056b238e.jpg)

> Use image 1 as the picture to edit. Change only the table top from white marble to dark walnut wood. Keep the cup, the saucer, the latte art, the spoon, the light and the blurred café behind exactly as in image 1. Keep the framing, the camera angle, the lighting and every detail not named above exactly as in image 1. No text, no logos, no watermark.

## Un objeto, un lugar y un aspecto

Tres imágenes de referencia, cada una con una tarea. El jarrón conserva su forma, la ventana trae la lluvia y las peras pintadas prestan solo su pincelada.

| ![Un jarrón verde salvia sobre fondo blanco](../media/vase.webp) | ![Un alféizar mojado de noche con luces de ciudad detrás](../media/window.webp) | ![Un gouache de dos peras y una jarra](../media/pears.webp) |
| --- | --- | --- |
| El producto | El lugar | El aspecto |

![El jarrón en el alféizar lluvioso, pintado al gouache](https://asset.cuddler.ai/lab/ad-library/v1/771c3035938c2b650e4028f95adcc1d1da5172a67d279a03f4f676a06107eb10.jpg)

Lo que salió: el jarrón en ese alféizar, con esa pintura.

**El bolso en las dunas, con luz editorial cálida**

![Un bolso de cuero marrón claro sobre una roca entre dunas](https://asset.cuddler.ai/lab/ad-library/v1/7739e1d02f7cd152b91912adb90de93b24ec7ee5826155c309f21177c6748827.jpg)

> Image 1 is the product: keep its shape, colour, material and details exactly. Image 2 is the setting: place the product naturally in this place. Image 3 is the style reference: render the whole picture in its look (its colour palette, its light and its medium, for example paint or black-and-white film), but do not copy its objects. One finished advertising picture; the product is the large, clear hero in the centre, filling about a third of the frame. No text, no lettering, no logos, no watermark anywhere in the picture.

**El mismo bolso junto a la ventana con lluvia**

![El bolso sobre un alféizar mojado de noche](https://asset.cuddler.ai/lab/ad-library/v1/c19762d4d936c034dc52cf64c1588a247dc001e43698d3537af972b1fbf4d3ef.jpg)

> Image 1 is the product: keep its shape, colour, material and details exactly. Image 2 is the setting: place the product naturally in this place. Image 3 is the style reference: render the whole picture in its look (its colour palette, its light and its medium, for example paint or black-and-white film), but do not copy its objects. One finished advertising picture; the product is the large, clear hero in the centre, filling about a third of the frame. No text, no lettering, no logos, no watermark anywhere in the picture.

**Y otra vez, como un fotograma de película en blanco y negro**

![El bolso junto a la ventana lluviosa, en blanco y negro](https://asset.cuddler.ai/lab/ad-library/v1/972e966409d830a97f8c572541ddf249e77ff4cf7f212b9342f8164775adc310.jpg)

> Image 1 is the product: keep its shape, colour, material and details exactly. Image 2 is the setting: place the product naturally in this place. Image 3 is the style reference: render the whole picture in its look (its colour palette, its light and its medium, for example paint or black-and-white film), but do not copy its objects. One finished advertising picture; the product is the large, clear hero in the centre, filling about a third of the frame. No text, no lettering, no logos, no watermark anywhere in the picture.

| Studio con Pro | Studio con Ultra | En la API |
| --- | --- | --- |
| **5** | **9** | **10** |

Imágenes de referencia en una petición. En Studio, seis o más necesitan Ultra.

## Elige transparente y no hay fondo que quitar

La imagen llega como un PNG con un canal alpha de verdad. Fíjate en las partes difíciles: pelillos de semilla, vidrio, pelaje. El tablero de cuadros quiere decir que ahí no hay nada.

**Pelillos de semilla, uno a uno**

![Un diente de león en semilla sobre un tablero de cuadros](https://asset.cuddler.ai/lab/ad-library/v1/d98a8ba3a289519baaacf18c4a277578b08844f004ca107e0f04399d2fccf805.jpg)

> Macro cut-out: a single dandelion seed head on a short stem, hundreds of fine white seed filaments radiating in a perfect sphere, every delicate hair sharp, soft studio light. Isolated single subject on a fully transparent background: no backdrop, no floor, no cast shadow, no frame. Keep the whole subject inside the central 55 percent of the frame with empty transparent space all around it. No lettering, words, numbers, labels or logos anywhere; every surface is plain. No watermark, no real brand marks, no recognisable real people.

**Vidrio que deja ver a través**

![Un vaso de café helado sobre un tablero de cuadros](https://asset.cuddler.ai/lab/ad-library/v1/71ef1f00cb4e74eaec36c5e9be88fd8958487e2da3af5eeb7abc6e575759d896.jpg)

> Product cut-out: a tall clear glass of iced coffee with milk swirling into it, clear ice cubes, water droplets of condensation on the glass and a sprig of fresh mint, crisp studio lighting showing the transparency and refraction of the glass. Isolated single subject on a fully transparent background: no backdrop, no floor, no cast shadow, no frame. Keep the whole subject inside the central 55 percent of the frame with empty transparent space all around it. No lettering, words, numbers, labels or logos anywhere; every surface is plain. No watermark, no real brand marks, no recognisable real people.

**Pelaje y bigotes**

![Un gato naranja de pelo largo sobre un tablero de cuadros](https://asset.cuddler.ai/lab/ad-library/v1/3b91a78243d5bcc2d296f285754c269fe1ae8a88c2965487dc683b9e302971a5.jpg)

> Pet product cut-out: a fluffy long-haired ginger cat sitting upright and looking slightly to the side, every strand of soft fur and the long whiskers sharply defined, warm studio light. Isolated single subject on a fully transparent background: no backdrop, no floor, no cast shadow, no frame. Keep the whole subject inside the central 55 percent of the frame with empty transparent space all around it. No lettering, words, numbers, labels or logos anywhere; every surface is plain. No watermark, no real brand marks, no recognisable real people.

**Una salpicadura con gotas sueltas**

![Vino tinto que salpica fuera de una copa sobre un tablero de cuadros](https://asset.cuddler.ai/lab/ad-library/v1/d6b8dfd618dddff4bf5be269c4f84c034c8f94b30d0d2ce50b77ed3cf16c0bd9.jpg)

> Beverage advertising cut-out: a crystal wine glass with red wine splashing up in a frozen crown, a few droplets suspended in the air, glossy highlights on the glass, high-speed studio photography. Isolated single subject on a fully transparent background: no backdrop, no floor, no cast shadow, no frame. Keep the whole subject inside the central 55 percent of the frame with empty transparent space all around it. No lettering, words, numbers, labels or logos anywhere; every surface is plain. No watermark, no real brand marks, no recognisable real people.

**Hierba seca, fina como plumas**

![Un ramo de hierba de la pampa seca sobre un tablero de cuadros](https://asset.cuddler.ai/lab/ad-library/v1/84148e5544dd6c3567e74644cc42331294a2dc26bba8e88b9c5fc0b625f72bda.jpg)

> Florist product cut-out: a loose bouquet of dried pampas grass plumes, bunny tails and small dried roses in soft cream, blush and terracotta tones, wrapped with a plain linen ribbon, feathery plumes sharply detailed. Isolated single subject on a fully transparent background: no backdrop, no floor, no cast shadow, no frame. Keep the whole subject inside the central 55 percent of the frame with empty transparent space all around it. No lettering, words, numbers, labels or logos anywhere; every surface is plain. No watermark, no real brand marks, no recognisable real people.

## Una frase, cinco cosas que encontrar

Parte solo de un texto.

![Un terrario de musgo con una cabaña diminuta de techo rojo en un alféizar soleado](https://cuddler.ai/brand/model-showcase/seedream55-terrarium-65dc67098e.webp)

- *a tiny moss forest*
- *a miniature red-roofed cabin*
- *a winding stone path*
- *droplets of condensation on the glass*
- *caustic reflections on the white tiles*

## Lo que cuesta una imagen

Studio muestra la cifra exacta antes de generar. Las imágenes de referencia suman un poco.

| Tamaño | Planes | Studio, una imagen | API, por imagen |
| --- | --- | --- | --- |
| 2K | Pro, Ultra | 10 créditos | $0.042 |

Studio se paga en créditos. La API muestra precios normales en dólares.

Precios a 28 de diciembre de 2026. Precios actuales: [Página del modelo](https://cuddler.ai/models/seedream-5-5).

## Úsalo cuando a la imagen le falte poco

Otras tareas piden otros modelos.

- Un cambio en una imagen que te gusta: [Seedream 5.5](https://cuddler.ai/studio?tab=image&imageModel=seedream-5.5)
- Una imagen en 4K: [Seedream 5](https://cuddler.ai/studio?tab=image&imageModel=seedream-5)
- Borradores rápidos por menos créditos: [Seedream 5.0 Flash](https://cuddler.ai/studio?tab=image&imageModel=seedream-5-flash)
- Animar la imagen después: [Seedance 2.6](https://cuddler.ai/studio?agent=idea&model=seedance-2.6)

## Trae una imagen. Cambia una cosa.

Studio se abre con Seedream 5.5 elegido y muestra el precio antes de generar.

[Abrir en Studio](https://cuddler.ai/studio?tab=image&imageModel=seedream-5.5) · [Usar en la API](https://platform.cuddler.ai/docs/images) · [Página del modelo](https://cuddler.ai/models/seedream-5-5)
