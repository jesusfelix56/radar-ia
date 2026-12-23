---
title: "BORRADOR – Eleven Lipsync: qué ofrece el modelo de sincronización labial de ElevenLabs para doblar vídeo"
description: Cómo describe ElevenLabs Eleven Lipsync, dónde está disponible y qué conviene comprobar antes de usarlo para doblar un vídeo. Documentación del 17 de diciembre de 2026, sin clip propio.
category: Guía
tags:
  - elevenlabs
  - video
  - doblaje
  - audio
relatedTools:
  - elevenlabs
draft: true
pubDate: 2026-12-23
updatedDate: 2026-12-23
---

> BORRADOR, pendiente de revisión. No es una prueba de Lo probamos: no hemos subido un clip ni medido un trabajo. Ordena el [blog](https://elevenlabs.io/blog/eleven-lipsync) y la [documentación de Lipsync](https://elevenlabs.io/docs/overview/capabilities/lipsync) del 17 de diciembre de 2026. No quites `draft: true` hasta probarlo con un clip real.

La [ficha de ElevenLabs](/herramientas/elevenlabs) y las guías de [locutar un pódcast](/guias/elevenlabs-locutar-podcast) o [un vídeo de YouTube](/guias/elevenlabs-youtube) hablan de voz. Esta página no las reescribe. Lipsync entra cuando la boca en pantalla tiene que coincidir con lo que se oye.

## Qué dice ElevenLabs que hace

El 17 de diciembre de 2026 ElevenLabs presentó Eleven Lipsync, su primer modelo de sincronización labial. Es un modelo de vídeo y audio a vídeo. El identificador en la API es `eleven_lipsync_v1`. Toma un vídeo ya grabado y ajusta los movimientos de la boca y de la parte inferior del rostro de quien habla en pantalla, para que coincidan con el audio original o con una pista de reemplazo.

La documentación es concreta con lo que no toca. Solo cambian la boca y la parte inferior de la cara. La identidad, la expresión y el resto del plano se quedan como se grabaron. Sincroniza únicamente a quien está hablando en pantalla. Un oyente en un plano de dos, o un plano de reacción, conserva la expresión original aunque en el audio haya voz.

Los trabajos se procesan de forma asíncrona. ElevenLabs escribe que suelen tardar varias veces la duración del vídeo. No hemos cronometrado un clip.

El blog lo sitúa junto a Eleven Dubbing v2.5: el doblaje lleva la voz, la emoción y el ritmo a otro idioma; Lipsync añade la capa de vídeo. También sirve fuera de la traducción. Cualquier audio nuevo vale, dice el blog, siempre que las frases de cada hablante conserven la duración original. La documentación pide, para un doblaje, que las líneas nuevas se acerquen a la duración de las originales, y avisa de que no hay un resultado perfecto garantizado en cada plano.

## Dónde está disponible

El blog lo da de alta el mismo día en ElevenAPI, ElevenCreative y el servidor MCP alojado de ElevenLabs. La documentación añade Lipsync como opción dentro de Dubbing, para proyectos de vídeo: el doblaje traduce el audio y Lipsync ajusta los labios al doblaje. Si ya tienes el audio, el trabajo suelto se crea con la API y el identificador `eleven_lipsync_v1`.

| Dónde | Qué dice la fuente |
| --- | --- |
| ElevenAPI | Disponible. Modelo `eleven_lipsync_v1` |
| ElevenCreative | Disponible |
| MCP alojado de ElevenLabs | Disponible |
| Dubbing | Opción en proyectos de vídeo, junto a Eleven Dubbing v2.5 |

Para el trabajo suelto, la documentación deja elegir el audio. Si omites `audio_file` y `audio_url`, sincroniza con la pista que ya trae el vídeo. Si aportas archivo o URL, esa pista sustituye a la original en la salida. También puedes pasar un vídeo y usar su audio.

## Casos de uso que documentan

ElevenLabs nombra, entre otros:

- Doblar un vídeo a cámara para otro idioma, de modo que la boca coincida con el doblaje.
- Sustituir un gancho de un anuncio o una línea de diálogo sin volver a grabar.
- Localizar formación, seminarios o mensajes internos cuando quien presenta sale en pantalla.

La misma documentación dice dónde baja la calidad: cara de perfil, manos o micrófono delante de la boca, movimiento rápido, cortes secos, o un plano en el que no está claro quién habla. Funciona mejor, escriben, en tomas largas y estables, con la cara visible, de frente y con buena luz. Solo admite vídeo pregrabado. No hay sincronización en directo, no crea vídeo a partir de una imagen y no deja elegir qué persona de un plano con varias se sincroniza.

Hay límites de archivo que conviene mirar antes de subir un máster. Cada archivo, vídeo o audio aparte, puede llegar a 3 GiB. El vídeo, hasta 60 minutos a 1080p o menos, o 15 minutos por encima de esa resolución y hasta 4K. El audio suelto no puede ser más largo que el vídeo: hasta un segundo de más se recorta, y un exceso mayor hace fallar el trabajo. Un audio más corto se acepta. La salida es un MP4 con la misma duración que el origen, a la resolución de origen hasta 4K. El cobro va por la duración del vídeo de origen. El 4K se factura a una tarifa más alta que hasta 1080p. Un trabajo fallido no se cobra. La API de Lipsync no está disponible en espacios con retención cero, ni con HIPAA, residencia de datos en la UE o en India.

Esta página no convierte esos límites en un precio en créditos. Esa cifra, si existe en el panel, hay que leerla allí.

Si el vídeo muestra a otra persona, el criterio de no usar imagen o voz ajenas sigue en la ficha de ElevenLabs. Un doblaje no autoriza a subir la cara de alguien sin permiso.

## Qué conviene comprobar antes de publicar

- [ ] Subir un clip corto, en español y en inglés, y mirar si la boca sigue el audio con naturalidad en un plano de frente.
- [ ] Anotar el tiempo de espera real frente a la duración del clip. La documentación solo dice «varias veces».
- [ ] Mirar en el panel de ElevenLabs cuántos créditos consume ese clip, y si el 4K cambia la tarifa como dice la documentación.
- [ ] Probar el mismo clip dentro de Dubbing, con Lipsync activado, y un trabajo suelto con `eleven_lipsync_v1`.
- [ ] Revisar un plano de dos personas y un plano de reacción: la documentación dice que el oyente no debería mover la boca.
