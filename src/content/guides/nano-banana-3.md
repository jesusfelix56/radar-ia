---
title: "BORRADOR – Nano Banana 3: qué publica Google para editar una imagen"
description: Dónde llega el modelo de imagen del 8 de diciembre de 2026, qué dice que sabe hacer y por qué dos tarifas oficiales no escriben el mismo céntimo. Sin haber generado una imagen.
category: Guía
tags:
  - imagen
  - gemini
  - google
relatedTools:
  - gemini
draft: true
pubDate: 2026-12-09
updatedDate: 2026-12-09
---

> BORRADOR, pendiente de revisión. No es una prueba de Lo probamos: no hemos generado ni retocado una imagen. Junta anuncios y tarifas leídos el 9 de diciembre de 2026. No quites `draft` hasta que Jesús lo contraste con una cuenta.

El 8 de diciembre de 2026 Google publicó Nano Banana 3, el modelo de imagen que presenta como el más preciso que tiene. El nombre da para un titular. Lo que importa, si buscas «editar una foto con Google» o «quitar el fondo en Gemini», es en qué producto aparece el botón y qué cobra cada tarifa. Esta página solo ordena eso.

La [ficha de Gemini](/herramientas/gemini) no cubre este modelo. Los euros de Plus y Pro siguen en esa ficha, con su fecha. Aquí no se han releído.

## Dónde dice Google que está

Los anuncios son del 8 de diciembre. «Empieza a llegar» no es «ya está en tu cuenta». Si el botón no sale, manda la pantalla, no el blog.

| Dónde | Quién, según la página | Fuente |
| --- | --- | --- |
| App de Gemini, Google Search y Gemini Notebook | Mayores de 18 años. En Search, con la sesión iniciada, en los idiomas y países donde existe AI Mode | [DeepMind](https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3/) y [Search](https://blog.google/products-and-platforms/products/search/nano-banana-3-search/) |
| Google Pics, y dentro de Docs, Presentaciones y Drive | Google AI Pro, Ultra o AI Pro for Education. En empresa, algunos planes Workspace Business y Enterprise | [DeepMind](https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3/) |
| Google Flow | Donde Flow esté disponible. El editor de imagen nuevo y las Flow Tools, solo en la web, con más herramientas en Pro y Ultra | [Flow](https://blog.google/innovation-and-ai/models-and-research/google-labs/google-flow-nano-banana-3/) |
| API de pago, AI Studio y Antigravity | Quien pague la API. En AI Studio, con clave de pago o siendo suscriptor Pro o Ultra | [DeepMind](https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3/) |
| Gemini para empresas, por API | Disponible de forma general ese día. El agente y Google Pics, en despliegue para algunos suscriptores | [Google Cloud](https://cloud.google.com/blog/products/ai-machine-learning/announcing-nano-banana-3) |

DeepMind añade que el modelo empieza a llegar a herramientas que ya usa mucha gente de diseño: Adobe, Figma Weave, Comfy y Unreal Engine. El anuncio de Cloud cita a Runway entre quienes lo integran. No hemos abierto esas pantallas.

En la app, el [anuncio de Gemini](https://blog.google/innovation-and-ai/products/gemini-app/nano-banana-3-gemini-app/) describe un editor que marca objetos sueltos, fondos transparentes y estilos propios: subes imágenes de referencia o guardas colores y tipografías, y los llamas con una arroba (`@estilopropio`). También dice que puedes pedir hasta cuatro imágenes a la vez, o hasta diez si tienes Google AI Pro o Ultra. Los límites, escribe, dependen de la suscripción. No publica un cupo mensual. No lo inventamos.

## Qué dice que sabe hacer

Es el texto de Google, no un antes y un después nuestro. [DeepMind](https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3/) lo resume así: el modelo separa lo que hay en la imagen y deja tocar una pieza sin rehacer el resto.

- Aislar un objeto con un toque, un garabato o una frase, y editarlo con el resto quieto.
- Partir una imagen plana en capas (fondo, objetos y texto) y rellenar lo que quedaba tapado.
- Recolorear con un código hexadecimal, o cambiar un texto nombrando la fuente.
- Fondo transparente, para un icono, una pegatina o un recorte.
- En la API y en Google Flow, un SVG con el texto editable. Sombras, etiquetas sobre superficies curvas y reflejos se adaptan a la escena, según ese anuncio.
- Salida nativa a 1K y 2K, con ampliación hasta 4K y 8K.
- Varias imágenes de referencia para mantener un estilo, y texto dentro de la imagen, también traducido.

La tarifa de la API, más abajo, usa el identificador `gemini-nano-banana-3`.

## Dos tarifas, y no escriben el mismo céntimo

La app de Gemini no pone un precio por imagen en esos anuncios. Quien paga es la suscripción, con los límites que vea en su cuenta. La cifra de abajo es de la API, en dólares de lista.

Leídas el 9 de diciembre de 2026:

- En la [tarifa de Gemini Developer API](https://ai.google.dev/gemini-api/docs/pricing), la fila de pago de Nano Banana 3 pone la entrada a 1,50 USD por millón de tokens (texto, imagen o vídeo) y la salida de imagen a 30 USD por millón. La nota traduce una imagen 1K (1024×1024) a 1.120 tokens y a 0,0336 USD. La de 2K, 1.680 tokens y 0,0504 USD. La de 4K, 3.780 tokens y 0,113 USD. La de 8K, 11.340 tokens y 0,3402 USD. En Batch la imagen baja a 15 USD por millón: la misma nota deja la de 1K en 0,0168 USD. La fila de precio del tramo gratuito dice «Not available».
- En [Model Garden](https://cloud.google.com/model-garden/pricing), la salida de imagen estándar también sale a 30 USD por millón de tokens, y la nota 5 redondea esos 1.120 tokens a 0,034 USD en 1K, 0,05 USD en 2K, 0,113 USD en 4K y 0,34 USD en 8K. El blog de Cloud del día 8 resume el 1K como «0,034 USD por imagen», el mismo precio que atribuye a Nano Banana 2.1. Hay además tarifa Priority (la salida de imagen, a 54 USD por millón) y Flex, Batch u Off-peak (a 15 USD por millón). Nano Banana 3, dice esa nota, no admite Flex.

0,0336 y 0,034 son el mismo cálculo con otro redondeo: 1.120 tokens a 30 USD el millón. No elegimos uno. Si la factura no cuadra con ninguno, manda el panel, no esta tabla.

Las capas tampoco se resumen en una frase. Model Garden dice que cada capa de la descomposición y del SVG cuenta como una imagen distinta. La nota de la API de desarrolladores dice que el SVG por capas (`svg_layering`) usa las tarifas normales de texto e imagen, sin un precio aparte. Las dos páginas están enlazadas. No las fundimos.

La búsqueda que el modelo puede hacer para apoyar la imagen tiene otro contador en la tarifa de desarrolladores: 5.000 peticiones de búsqueda al mes compartidas con el resto de modelos Gemini 3 y posteriores, y luego 14 USD por cada 1.000, con un tope de 1.500 al día. Una imagen «con conocimiento de la web» puede sumar ese cargo. No está dentro de los 0,0336 USD.

En esa misma tabla, la fila «Used to improve our products» marca «No» en el tramo de pago. En la columna del tramo gratuito marca «Yes», aunque el precio de ese tramo figure como no disponible. Si vas a subir una foto de cliente, la casilla que importa es la del plan que estás pagando, leída ese día.

## La marca invisible no es el pie de foto

DeepMind escribe que cada imagen generada o editada con Nano Banana 3 lleva la marca SynthID, que no se ve, y credenciales C2PA. Para mirar el origen señala la app de Gemini, Google Search, Gemini en Chrome, o subir el archivo al detector de SynthID.

Eso no sustituye el aviso que tiene que entender quien abre la página. La guía de [publicar una imagen generada](/guias/publicar-una-imagen-generada) separa la marca del archivo y el texto visible. Esta ficha no repite el reglamento.

## Qué queda fuera

No hay una prueba de si el objeto se queda quieto, de si el texto en español sale bien o de cuántas generaciones caben en Plus. Cuando alguien de la redacción lo use unas semanas, la ficha de Gemini podrá decirlo con fecha. Hasta entonces, el botón de tu cuenta y la tarifa del día mandan más que este borrador.
