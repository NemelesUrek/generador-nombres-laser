# Generador de nombres para corte láser

Herramienta web gratuita para generar nombres en **SVG** listos para corte láser en MDF, acrílico y madera: eliges el nombre, el estilo de letra y el alto real en milímetros, ves el ancho estimado y descargas el archivo. Con las fuentes cursivas de Google Fonts el SVG se descarga **convertido a curvas (trazados)**, listo para LightBurn o Inkscape sin depender de tener la fuente instalada. También arma el mensaje de pedido por WhatsApp para tu taller.

**Demo:** https://nemelesurek.github.io/generador-nombres-laser/

![Vista previa de la herramienta](preview.png)

*Imagen de vista previa generada localmente con la fuente Great Vibes (no es captura de pantalla).*

## Qué hace

- Vista previa en vivo con 9 estilos: fuentes cursivas reales de Google Fonts (Great Vibes, Pacifico, Dancing Script y Satisfy, con `font-display: swap`) más fuentes del sistema.
- Tamaño real en mm: alto configurable, presets comunes (esfera 110 mm, letrero 150 mm, nombre grande 200 mm) y ancho estimado midiendo la fuente en el navegador.
- **SVG convertido a curvas**: con Great Vibes, Pacifico, Dancing Script y Satisfy, la herramienta descarga la fuente real y genera trazados (`<path>`) con opentype.js, escalados para que el alto del glifo sea exacto en mm. Si la conversión falla (sin red o fuente del sistema), descarga el SVG como texto y avisa en pantalla.
- **Modo lista de nombres**: pega varios nombres, uno por línea, míralos en rejilla, ve el precio total del lote y descarga un solo SVG con todos acomodados en filas sin traslaparse, en hoja de hasta 600 mm de ancho.
- **Exportación DXF** en mm (unidades declaradas, entidades `LWPOLYLINE` y `CIRCLE` en capa `CORTE`) generado desde los mismos trazados a curvas, para software que prefiere DXF.
- **Agujero para colgar** opcional con pestaña circular y diámetro configurable, y **base/línea de unión** bajo el nombre para letreros de mesa; ambos salen en SVG y DXF.
- **Vectorizador de imagen** guiado en 4 pasos: sube un logo o silueta (todo local, nada se sube a servidor), ajusta umbral blanco/negro e inversión, limpia manchas por tamaño mínimo, elige ancho en mm y descarga SVG o DXF con contornos cerrados. Ideal para logos de alto contraste; las fotos complejas no vectorizan bien.
- **Interfaz ES/EN** con interruptor de idioma (español por defecto).
- Descarga SVG con dimensiones físicas (`width`/`height` en mm) y trazo rojo fino, listo para importar.
- Estimador de precio editable por pieza con cantidad y total estimado.
- Botón de pedido por WhatsApp con el mensaje ya redactado (cantidad, nombre, material, fuente y medidas).
- Botones para compartir: copiar enlace, WhatsApp y Facebook, con meta Open Graph/Twitter para que el enlace se vea bien al compartirlo.
- El SVG descargado indica la fuente elegida por nombre en un comentario, para instalarla o convertir a curvas sin adivinar.
- Un solo archivo HTML, sin dependencias pesadas, sin registro y sin servidor: todo corre en el navegador (las fuentes cursivas se cargan de Google Fonts).

## Comparación honesta

| Función | Esta herramienta | single-line-text | Tagify3D | TopoStack / rackcut |
|---|---|---|---|---|
| Nombres cursivos a curvas para corte | ✅ | ❌ (fuentes de una línea para grabado) | ❌ (placas 3D) | ❌ (mapas/paneles) |
| SVG + DXF en mm | ✅ | ✅ | STL | SVG / SVG+STL |
| Modo lote de nombres | ✅ | ✅ (un archivo por nombre) | ❌ | ❌ |
| Vectorizar imagen/logo | ✅ | ❌ | ❌ | ❌ |
| Agujero para colgar / base | ✅ | ❌ | ✅ (loop/agujeros 3D) | ✅ (paneles) |
| Precio estimado + pedido WhatsApp | ✅ | ❌ | ❌ | ❌ |
| Idiomas | ES/EN | 6 idiomas | EN | EN |
| Dominio propio, CI/releases | ❌ (GitHub Pages) | ❌ | ✅ dominio | ✅ |

## Uso en tu software de corte

1. Descarga el SVG.
2. Ábrelo en LightBurn, Inkscape o tu programa de corte. Si elegiste una fuente cursiva de Google Fonts, ya viene convertido a curvas: no necesitas la fuente instalada.
3. Solo si la herramienta avisó que bajó como texto (fuente del sistema o sin red), convierte el texto a curvas/trazados antes de cortar.
4. Ajusta potencia y velocidad según tu máquina y material.

## Correr en local

Abre `index.html` en cualquier navegador. No necesita instalación; con internet carga las fuentes cursivas de Google Fonts y sin internet usa las del sistema.

## English

Free single-file web tool that generates laser-cutting name SVGs and DXFs at real millimeter size, converted to outlines (paths) for the Google Fonts script faces, with a batch name-list mode, hanging hole and base options, a guided image-to-SVG/DXF vectorizer for logos and silhouettes, ES/EN interface, live preview, a price estimator and a WhatsApp order link. Open `index.html` in any browser.

## Cómo compartirla

- Copia el enlace de la demo y mándalo a tu grupo de talleres: https://nemelesurek.github.io/generador-nombres-laser/
- O usa los botones de compartir por WhatsApp y Facebook dentro de la herramienta; el enlace lleva título, descripción e imagen para verse bien en el chat.
- Si la usas para vender, pon tu WhatsApp en el campo del taller y comparte la demo con tus clientes para que elijan nombre, fuente y tamaño antes de pedir.

## Apoya el proyecto

Si esta herramienta te sirvió en tu taller, apóyame con una ⭐ estrella en este repositorio y siguiendo nuestra página de Facebook [3Dx77](https://www.facebook.com/3Dx77print), donde subimos productos personalizados en impresión 3D y corte láser, ideas y promociones. ¡Gracias!

## Autor

[NemelesUrek](https://github.com/NemelesUrek) — impresión 3D, corte láser y desarrollo de software en Jilotepec, México.

## Licencia

MIT. Úsalo en tu taller, modifícalo y compártelo.
