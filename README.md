# Max/MSP · Del concepto al motor nativo

[![Curso: leer en línea](https://img.shields.io/badge/Curso-Leer_en_l%C3%ADnea-C2B0FF)](https://curso-max.pajarobobo.xyz/)
[![Laboratorio: abrir el patch](https://img.shields.io/badge/Laboratorio-Patch_.maxpat-FFAB75)](https://curso-max.pajarobobo.xyz/patches/modulo-01/laboratorio_01.maxpat)
[![Material: descargar patches](https://img.shields.io/badge/Material-Patches_en_ZIP-BFC3D3)](https://curso-max.pajarobobo.xyz/curso-maxmsp-patches-completos.zip)

Libro abierto en español sobre programación musical y multimedia con Max/MSP. Empieza con una pregunta concreta —qué ocurre cuando un mensaje recorre un cable— y llega al procesamiento de audio con MSP y Gen~, la polifonía y el desarrollo de extensiones con el SDK de Max.

## ¿Por qué importa el orden de los cables?

[![Esquema del laboratorio 01: trigger envía el valor 7 primero a la entrada derecha de la suma, que lo guarda, y después a la izquierda, que dispara el resultado 14.](docs/portada-orden-de-ejecucion.svg)](https://curso-max.pajarobobo.xyz/01-fundamentos/01-dataflow-y-inlets/)

**Pruébalo en Max.** Descarga el [laboratorio 01](https://curso-max.pajarobobo.xyz/patches/modulo-01/laboratorio_01.maxpat) y busca **Escenario 1: Operaciones Aritméticas**. En la rama marcada **Correcto (`[t i i]`)**, introduce `7` en la caja numérica superior. Debajo de `[+]` debes ver `14`. Cambia el `7` por `3`: la salida debe pasar directamente a `6`, no a `10`.

La clave está en `[t i i]`: sus dos salidas envían el mismo entero, pero la derecha se ejecuta primero. Así, cuando la entrada izquierda de `[+]` dispara la suma, la derecha ya contiene el valor nuevo. La portada es un esquema de esa rama, no una captura de una sesión de Max. [Leer la explicación del módulo 1.1 →](https://curso-max.pajarobobo.xyz/01-fundamentos/01-dataflow-y-inlets/)

## Por dónde empezar

| Si quieres… | Empieza aquí |
|---|---|
| Abrir tu primer patch y distinguir edición de ejecución | [Anatomía de la interfaz y modos de operación](https://curso-max.pajarobobo.xyz/00-prologo/01-anatomia-de-la-interfaz-y-modos-de-operacion/) |
| Entender por qué una señal de audio no se trata como un mensaje | [Señal, control e hilo de audio](https://curso-max.pajarobobo.xyz/03-dsp-y-audio-digital/01-signal-vs-control-y-audio-thread/) |
| Seguir el curso completo o trabajar sin conexión en Max | [Índice del libro](https://curso-max.pajarobobo.xyz/) · [Descargar los patches (.zip)](https://curso-max.pajarobobo.xyz/curso-maxmsp-patches-completos.zip) |

El libro se lee en el navegador. Para manipular los archivos `.maxpat` necesitas Max. En este repositorio puedes consultar [los capítulos](book/src/content/docs/), [los patches por módulo](book/public/patches/) y [las referencias bibliográficas](book/src/content/docs/referencias-bibliograficas.md).
