---
title: "BORRADOR – Claude Opus 5.6, Sonnet 5.6 y Quick Write: qué publicó Anthropic en diciembre de 2026"
description: Qué entra en el plan gratuito de Claude, qué cobra la API por Opus 5.6 y Sonnet 5.6, y qué documenta Quick Write en escritorio. Leído el 23 de diciembre de 2026, sin haberlo probado.
category: Guía
tags:
  - claude
  - modelos
  - precios
  - dictado
relatedTools:
  - claude
draft: true
pubDate: 2026-12-23
updatedDate: 2026-12-23
---

> BORRADOR, pendiente de revisión. No es una prueba de Lo probamos: no hemos abierto una cuenta ni dictado en Claude Desktop. Ordena el [changelog](https://claude.com/changelog/claude-opus-5-6-and-sonnet-5-6), la [documentación de modelos](https://platform.claude.com/docs/en/models/opus-5-6/overview.md) y el [centro de ayuda de Quick Write](https://support.claude.com/en/articles/18981055-use-quick-write-in-claude-desktop), leídos el 23 de diciembre de 2026. No quites `draft: true` hasta que Jesús lo contraste en su cuenta.

La [ficha de Claude](/herramientas/claude) no cubre este lanzamiento. Sus precios siguen con la fecha que ya tienen. Si el selector de tu cuenta no coincide con lo de abajo, manda el selector.

## Dónde dice Anthropic que entra

El 21 de diciembre de 2026 Anthropic dio por disponibles Claude Opus 5.6 y Claude Sonnet 5.6. El changelog los presenta como mejora de Opus 5.5 y Sonnet 5.5 en programación y trabajo profesional. Opus 5.6, escribe, puede trabajar horas con poca supervisión en encargos largos, como auditar un repositorio grande o seguir una caída hasta la causa. Sonnet 5.6 lo deja para el trabajo diario: corregir errores, redactar informes, rellenar formularios. Es su descripción, no una sesión nuestra.

Puedes usar los dos en las apps de Claude y en Claude Code con un plan de pago. Sonnet 5.6 también entra en las apps de Claude en el plan Free. En Enterprise vienen apagados por defecto: quien administra puede encenderlos en Organization settings > Models. El 5 de enero de 2027, Enterprise actualiza el acceso y los valores por defecto según la configuración vigente, salvo que se desactive antes. También están en AWS, Google Cloud y Microsoft Foundry.

El changelog no nombra un país. No lo traduzcas a «ya está en todas las cuentas de España».

| Qué | Qué escribe Anthropic |
| --- | --- |
| Lanzamiento | 21 de diciembre de 2026, disponibilidad general |
| Apps de Claude y Claude Code | Opus 5.6 y Sonnet 5.6 en planes de pago |
| Plan Free | Sonnet 5.6 en las apps de Claude |
| Enterprise | Apagados por defecto. El administrador los activa en Organization settings > Models. El 5 de enero de 2027 se actualizan acceso y valores por defecto según la configuración vigente, salvo que se desactive antes |
| Nubes | AWS, Google Cloud y Microsoft Foundry |

## Lo que cobra la API, y el cambio que rompe un cliente

En la Claude Platform los identificadores son `claude-opus-5-6` y `claude-sonnet-5-6`. El changelog dice que la tarifa de entrada y de salida es la misma que la de los modelos 5.5. La ficha de Opus 5.6, y la tabla que compara con Sonnet 5.6, dejan estas cifras base por millón de tokens.

| | Opus 5.6 | Sonnet 5.6 |
| --- | --- | --- |
| Identificador | `claude-opus-5-6` | `claude-sonnet-5-6` |
| Ventana de contexto | 1 millón de tokens | 1 millón de tokens |
| Salida máxima | 128.000 tokens | 128.000 tokens |
| Precio base (entrada / salida) | 4 / 20 USD | 2 / 10 USD |
| Pensamiento | Adaptativo, siempre activo | Adaptativo, siempre activo |
| Esfuerzo por defecto | `medium` | `medium` |
| Corte de conocimiento | Octubre de 2026 | Octubre de 2026 |
| Zero Data Retention | Opción para clientes Enterprise elegibles | La ficha de Opus no lo atribuye a Sonnet |

Opus 5.6 pide retención de 30 días salvo que la organización pueda usarlo con retención cero. En la API, una petición que no cumple eso devuelve un error 400. Sonnet 5.6 no lleva esa nota en la ficha que hemos leído.

Hay dos cambios de API que el changelog marca en los dos modelos. Las salidas estructuradas (`structured outputs`) dejan de garantizar coincidencia exacta con el esquema. Los resúmenes de pensamiento (`thinking summaries`) ya no se transmiten en streaming. En Sonnet 5.6, el pensamiento pasa a estar siempre activo. Si un cliente daba por hecha la coincidencia con el esquema o leía el pensamiento en el flujo, hay que mirarlo antes de cambiar el identificador.

## Quick Write, en beta y en el escritorio

[Quick Write](https://support.claude.com/en/articles/18981055-use-quick-write-in-claude-desktop) está en beta en los planes Free, Pro, Max y Ultra. Pide Claude Desktop 19.28495.0 o superior, en macOS 14 o posterior, Windows, o Linux con X11. Wayland no está soportado.

Mantienes pulsada una tecla, hablas y el texto se escribe en el cursor de casi cualquier aplicación. Para dictar: Command derecha en macOS, Ctrl derecha en Windows y Linux. Si «Clean up dictation» está activo, Claude limpia el dictado antes de escribirlo. Si no hay dónde escribir, el texto va al portapapeles. El dictado se corta solo a los dos minutos.

«Write for me» pide redacción o edición por voz o por texto, sin abrir un chat. Por voz: Command derecha + Option derecha en macOS, o Ctrl derecha + Mayús derecha en Windows y Linux. Por texto: Option derecha en macOS, o Alt derecha en Windows y Linux. Esc cancela. Si Claude está limpiando el dictado, Esc escribe las palabras tal como las dijiste.

La ayuda avisa de límites que conviene leer antes de dictar un contrato. No escribe en terminales, gestores de contraseñas, campos seguros ni en lo que no sea un campo de texto. En editores de código, un texto de más de una línea ofrece copiar, no pegarlo solo. Las peticiones y los dictados limpios no aparecen en el historial del chat, pero cuentan para el cupo. El audio no se guarda. El texto dictado tampoco, salvo que Claude lo limpie o le pidas que trabaje sobre él. Quick Write no usa esas peticiones para entrenar modelos, salvo que un filtro de seguridad las marque.

Nada de esto dice si una cuenta Free en España ya muestra Sonnet 5.6, ni si el dictado en castellano sale usable. Cuando alguien de la redacción lo abra, se podrá bajar este borrador. Hasta entonces, el changelog y el selector mandan más que esta página.

## Qué conviene probar antes de publicar

- [ ] Comprobar si Sonnet 5.6 aparece en una cuenta Free en España, y si Opus 5.6 y Sonnet 5.6 salen en un plan de pago y en Claude Code.
- [ ] Comprobar si Quick Write aparece en Claude Desktop con esa cuenta, en el sistema que se vaya a documentar.
- [ ] Dictar un párrafo en español con la tecla de dictado, con y sin limpieza, y anotar si el texto llega al cursor.
- [ ] Probar «Write for me» por voz y por texto en una app corriente (un correo, un documento) y ver dónde no escribe.
- [ ] Si se documenta la API, confirmar que un cliente que exigía esquema exacto o resúmenes de pensamiento en streaming falla como dice el changelog.
