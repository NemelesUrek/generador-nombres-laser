# Generador de nombres para corte láser

Herramienta web gratuita para generar nombres en **SVG** listos para corte láser en MDF, acrílico y madera: eliges el nombre, el estilo de letra y el alto real en milímetros, ves el ancho estimado y descargas el archivo. También arma el mensaje de pedido por WhatsApp para tu taller.

**Demo:** https://nemelesurek.github.io/generador-nombres-laser/

## Qué hace

- Vista previa en vivo con 9 estilos: fuentes cursivas reales de Google Fonts (Great Vibes, Pacifico, Dancing Script y Satisfy, con `font-display: swap`) más fuentes del sistema.
- Tamaño real en mm: alto configurable, presets comunes (esfera 110 mm, letrero 150 mm, nombre grande 200 mm) y ancho estimado midiendo la fuente en el navegador.
- Descarga SVG con dimensiones físicas (`width`/`height` en mm) y trazo rojo fino, listo para importar.
- Estimador de precio editable por pieza con cantidad y total estimado.
- Botón de pedido por WhatsApp con el mensaje ya redactado (cantidad, nombre, material, fuente y medidas).
- Botones para compartir: copiar enlace, WhatsApp y Facebook, con meta Open Graph/Twitter para que el enlace se vea bien al compartirlo.
- El SVG descargado indica la fuente elegida por nombre en un comentario, para instalarla o convertir a curvas sin adivinar.
- Un solo archivo HTML, sin dependencias pesadas, sin registro y sin servidor: todo corre en el navegador (las fuentes cursivas se cargan de Google Fonts).

## Uso en tu software de corte

1. Descarga el SVG.
2. Ábrelo en LightBurn, Inkscape o tu programa de corte.
3. Convierte el texto a curvas/trazados antes de cortar y verifica que la fuente exista en esa computadora; si no, el ancho puede cambiar.
4. Ajusta potencia y velocidad según tu máquina y material.

## Correr en local

Abre `index.html` en cualquier navegador. No necesita instalación; con internet carga las fuentes cursivas de Google Fonts y sin internet usa las del sistema.

## English

Free single-file web tool that generates laser-cutting name SVGs at real millimeter size, with live preview, width estimation, a price estimator and a WhatsApp order link. Open `index.html` in any browser; convert text to outlines in LightBurn/Inkscape before cutting.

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
