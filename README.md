# Generador de nombres para corte láser

Herramienta web gratuita para generar nombres en **SVG** listos para corte láser en MDF, acrílico y madera: eliges el nombre, el estilo de letra y el alto real en milímetros, ves el ancho estimado y descargas el archivo. Con las fuentes cursivas de Google Fonts el SVG se descarga **convertido a curvas (trazados)**, listo para LightBurn o Inkscape sin depender de tener la fuente instalada. También arma el mensaje de pedido por WhatsApp para tu taller. **Sin cuenta y todo local**: nada se sube a un servidor, ni tus nombres, ni tu imagen, ni tu fuente.

**Demo:** https://nemelesurek.github.io/generador-nombres-laser/

![Vista previa de la herramienta](preview.png)

*Imagen de vista previa generada localmente con la fuente Great Vibes (no es captura de pantalla).*

## Qué hace

- Vista previa en vivo con 9 estilos: fuentes cursivas reales de Google Fonts (Great Vibes, Pacifico, Dancing Script y Satisfy, con `font-display: swap`) más fuentes del sistema.
- Tamaño real en mm: alto configurable, presets comunes (esfera 110 mm, letrero 150 mm, nombre grande 200 mm) y ancho estimado midiendo la fuente en el navegador.
- **SVG convertido a curvas**: con Great Vibes, Pacifico, Dancing Script y Satisfy, la herramienta descarga la fuente real y genera trazados (`<path>`) con opentype.js, escalados para que el alto del glifo sea exacto en mm. Si la conversión falla (sin red o fuente del sistema), descarga el SVG como texto y avisa en pantalla.
- **Soldadura de letras en una pieza** (interruptor, activado por defecto): une geométricamente los contornos que se tocan en un solo contorno exterior —con sus huecos, p. ej. el centro de la «a»— para cortar el nombre como una sola pieza, en SVG y DXF. Usa [polygon-clipping](https://github.com/mfogel/polygon-clipping) (MIT) cargado por CDN solo al descargar; si la red falla, descarga sin soldar y avisa.
- **Modo lista de nombres con nesting**: pega varios nombres, uno por línea, míralos en rejilla, ve el precio total del lote y descárgalos acomodados en hojas de material de medida configurable (presets 600×400 y 900×600 mm o personalizada) con separación entre piezas ajustable (slider + número). Si no cabe en una hoja, se agregan hojas apiladas en el mismo archivo, marcadas con rectángulo punteado de referencia, y se avisa si alguna pieza supera el tamaño de hoja.
- **Sube tu fuente propia** (.ttf/.otf): se lee localmente en el navegador, se usa en la vista previa y en la conversión a curvas/DXF, y se muestra su nombre real. Nunca se sube a ningún servidor.
- **Exportación DXF** en mm (unidades declaradas, entidades `LWPOLYLINE` y `CIRCLE` en capa `CORTE`) generado desde los mismos trazados a curvas, para software que prefiere DXF.
- **Plantillas** con tamaño configurable y nombre auto-ajustado para caber: **esfera navideña** (círculo de corte + nombre dentro + agujero para colgar + anillo interior de grabado), **letrero** rectangular redondeado con marco interior de grabado y **monograma** circular con la inicial. Se reflejan en SVG, DXF, PNG y PDF, también en modo lista (una plantilla por nombre).
- **Capas corte/grabado** (interruptor): añade el contorno interior del nombre en **azul** además del corte **rojo**; en el SVG van en grupos `capa-corte`/`capa-grabado` y en el DXF en capas `CORTE` (rojo) y `GRABADO` (azul), la convención de LightBurn.
- **Placa trasera / backing con offset** (interruptor + margen en mm con slider y número): contorno exterior desplazado alrededor del nombre soldado —desplazamiento por normal exterior con unión booleana de polígonos— para cortar una placa trasera de otro color y pegar el nombre encima. Si la librería booleana no carga por red, degrada a placa rectangular redondeada y avisa en pantalla.
- **Exportar PNG 300 dpi** (rasterizado local del SVG en canvas, con tope de 10,000 px por lado) y **PDF vectorial en mm exactos** (página del tamaño real de la hoja, trazos rojo/azul, generado a mano sin dependencias), además de SVG y DXF.
- **Agujero para colgar** opcional con pestaña circular y diámetro configurable, y **base/línea de unión** bajo el nombre para letreros de mesa; ambos salen en SVG y DXF.
- **Vectorizador de imagen** guiado en 4 pasos: sube un logo o silueta (todo local, nada se sube a servidor), ajusta el umbral blanco/negro con slider **o escribiendo el número (0–255)**, sincronizados en ambos sentidos, o deja que el **umbral automático (Otsu)** lo proponga. Incluye inversión, desenfoque previo anti-ruido JPEG, limpieza de manchas por tamaño mínimo (slider + número), **simplificación de nodos Douglas-Peucker** con tolerancia ajustable y **suavizado de curvas Chaikin** que conserva las esquinas agudas, con vista previa del trazado en rojo superpuesta y conteo de contornos/nodos antes de descargar SVG o DXF en mm. Ideal para logos de alto contraste; las fotos complejas no vectorizan bien. La imagen no sale de tu navegador. Algoritmos estándar implementados en el propio archivo, con parámetros inspirados en [Potrace](https://potrace.sourceforge.net/) (`turdsize`, `alphamax`, `opttolerance`), [ImageTracerJS](https://github.com/jankovicsandras/imagetracerjs) (`pathomit`, `blurradius`, tolerancias de línea/curva) y el flujo de Inkscape Trace Bitmap (umbral, suprimir manchas, suavizar esquinas, optimizar trazados).
- **Editor de imagen previo** sobre la propia imagen, todo local: recorte por porcentaje (izq/arriba/der/abajo), rotación 90° y enderezado fino, brillo y contraste (slider + número), pincel para borrar manchas (pintar blanco) o rellenar huecos (pintar negro) directamente sobre el lienzo, con deshacer y restablecer.
- **Umbral adaptativo Bradley-Roth** (interruptor + sensibilidad): umbral local por ventana para fotos con sombras o luz desigual, donde el umbral fijo se come medio logo. **Morfología** erosión/dilatación en px (slider + número) antes de trazar: dilata trazos débiles o erosiona para separar letras pegadas.
- **Precisión láser**: compensación de **kerf** configurable en mm (desplaza el contorno kerf/2 hacia afuera y los huecos hacia adentro, como el Kerf Offset de LightBurn; no activar si ya se compensa ahí), **tolerancia de aplanado Bézier** configurable para las curvas del nombre, aviso de **detalles menores de X mm** que pueden perderse al cortar y **verificación de dimensiones reales de salida** (diseño vs salida con kerf) antes de descargar.
- **Puentes stencil automáticos** (interruptor + ancho en mm): detecta centros encerrados flotantes (centro de la O, a, e) y los une con el resto de la pieza con un puente recto por el camino más corto, para que no se caigan al cortar. Mínimo útil ~1.5 mm en madera/acrílico.
- **Detector de islas en nombres**: analiza el nombre renderizado y pinta en **rojo** las piezas sueltas (puntos de i, acentos, letras desconectadas) con aviso de cuántas se caerían si no se sueldan o unen.
- **Cake topper** (palito inferior con largo/ancho configurables) y **base ranurada paramétrica**: dos pestañas bajo el nombre más placa base con ranuras de espesor de material + kerf, para ensamblar sin pegamento.
- **Perfiles CAM de exportación** (LightBurn, RDWorks, xTool, Glowforge, LaserGRBL y genérico): ajustan colores de corte/grabado, capas y colores DXF, formato recomendado y avisos de incompatibilidad (p. ej. Glowforge: SVG/PDF, no DXF; no duplicar kerf con LightBurn). **Cuadro testigo 20×20 mm** opcional en SVG/DXF para verificar escala al importar.
- **Galga de prueba de kerf descargable** (SVG y DXF): tira de 10 cuadrados de 10×10 mm; córtalos, júntalos, mide el largo total `L` y calcula `k=(100-L)/10` mm. **Perfiles de kerf por material** (diodo/CO₂ × MDF/acrílico/triplay) como valores de partida editables que se aplican a nombres, vectorizador y ranura.
- **Auto-unión de acentos y puntos i/j**: desplaza piezas pequeñas flotantes hacia abajo hasta solape mínimo con la letra principal antes de soldar. **Thicken / engrosar trazo** configurable en mm para fuentes finas.
- **Doble umbral Cutoff+Threshold** en el vectorizador (rango de luminancia, estilo LightBurn Trace) y **canal alfa** configurable: transparente como fondo o ignorar alfa.
- **Copiar SVG para LightBurn** al portapapeles con cascada de respaldo (Clipboard API → `execCommand` → descarga si todo falla).
- **Semáforo de Corte** 🟢🟡🔴: diagnóstico antes de cortar con componentes/islas sueltas, uniones estrechas <1.5 mm aprox., segmentos duplicados, conteo de nodos y detalles pequeños. El DXF además **elimina contornos duplicados y vértices repetidos**.
- **Lote CSV / lista pegada** (primera columna), salto de línea dentro del nombre con `|` (p. ej. `María|José`), **ancho máximo por pieza** con auto-escala, **guardar/cargar proyecto .json** y **presets por URL** (`#preset=…`) para compartir una configuración exacta.
- **Sube tu modelo SVG** (forma/marco de las letras): silueta, marco, esfera, letrero o adorno en `.svg`, leído localmente sin servidor. Extrae `path`, `circle`, `ellipse`, `rect`, `polygon`, `polyline` y `line` (con transformaciones `translate/scale/rotate/matrix/skew` y arcos/curvas aplanados), lo escala a mm con ancho configurable (slider + número), lo muestra en la vista previa, centra el nombre dentro auto-ajustándolo para caber (con desplazamiento X/Y en mm) y lo descarga combinado en SVG/DXF/PNG/PDF, en capa de corte o de grabado a elegir. Por seguridad se ignoran scripts, imágenes, `foreignObject`, texto, `use` y referencias externas, y se avisa cuántos elementos se ignoraron o si no hay formas utilizables.
- **Proyecto LightBurn `.lbrn2`**: descarga directa en el formato de proyecto de LightBurn (XML), con capa de grabado (C01 azul) corriendo primero y capa de corte (C02 rojo) al final, y orden de corte **de adentro hacia afuera** (interiores y agujeros antes que el perímetro, para que la pieza no se mueva). También desde el vectorizador. El formato no está documentado oficialmente; la estructura sigue las notas públicas de interoperabilidad de [lightburn-mcp](https://github.com/rdominelli/lightburn-mcp/blob/main/docs/FORMAT.md) (`LightBurnProject`, `CutSetting` por índice, `Shape Type="Path"` con `VertList`/`PrimList`, mm con Y hacia arriba). No fija velocidad ni potencia: ajústalas por capa en LightBurn antes de cortar.
- **Texto en arco/círculo**: curvatura configurable en grados (slider + número, positivo arco arriba, negativo abajo) aplicada a los contornos reales del nombre, para esferas, letreros redondos y cake toppers.
- **Monograma partido (split monogram)**: plantilla con inicial grande dentro de un círculo, franja horizontal al centro y el nombre completo en la franja, auto-ajustado.
- **SVG Doctor** al subir tu modelo: cierra contornos abiertos, elimina duplicados y manchitas, aplana transformaciones, detecta islas internas que se caerían al cortar y ofrece **puentes** para sujetarlas, con reporte de limpieza en lenguaje simple («cerré 1 contorno, quité 1 duplicado…»).
- **Línea central (centerline/esqueleto)** en el vectorizador: adelgazamiento Zhang-Suen a 1 px y trazado como polilíneas abiertas, para grabar firmas, dibujos y texto fino en una sola pasada en vez de contornear el trazo. Sale en SVG (sin cerrar), DXF (polilíneas abiertas) y `.lbrn2`.
- **Guía para principiantes** «¿Primera vez? Así de fácil» visible en la página: 4 pasos en lenguaje simple, qué hace cada opción con ejemplos, glosario breve (SVG, DXF, kerf, umbral, curvas) y errores comunes, todo plegable y en ES/EN.
- **Interfaz por pasos**: 1 Diseña, 2 Ajusta, 3 Descarga, con vista previa protagonista (fija en escritorio, primero en móvil), opciones avanzadas plegables cerradas por defecto, plantillas con iconos, controles táctiles grandes, tema oscuro cálido tipo láser y tema claro opcional. Responsive y accesible (labels, foco visible, contraste).
- **Interfaz ES/EN** con interruptor de idioma (español por defecto).
- Descarga SVG con dimensiones físicas (`width`/`height` en mm) y trazo rojo fino, listo para importar.
- Estimador de precio editable por pieza con cantidad y total estimado.
- Botón de pedido por WhatsApp con el mensaje ya redactado (cantidad, nombre, material, fuente y medidas).
- Botones para compartir: copiar enlace, WhatsApp y Facebook, con meta Open Graph/Twitter para que el enlace se vea bien al compartirlo.
- El SVG descargado indica la fuente elegida por nombre en un comentario, para instalarla o convertir a curvas sin adivinar.
- Un solo archivo HTML, sin dependencias pesadas, sin registro y sin servidor: todo corre en el navegador (las fuentes cursivas se cargan de Google Fonts).

## Guía rápida para principiantes

1. **Escribe el nombre** (o pega una lista, uno por línea). Ejemplo: Valentina.
2. **Elige estilo y tamaño** en milímetros (mm). 110 mm es como una esfera grande; 200 mm, un letrero. Si quieres, sube tu propio modelo SVG como marco y el nombre se centra solo.
3. **Mira la vista previa** «Así se verá». Lo pintado en rojo son piezas sueltas (como el punto de la i).
4. **Descarga y corta** con «Descargar SVG a curvas» y ábrelo en LightBurn o tu programa de corte. Ya va en tamaño real, no lo reescalas.

**Glosario breve:** **SVG** = archivo de líneas que tu máquina entiende. **DXF** = otro formato de líneas, común en CNC. **Curvas** = las letras se vuelven dibujo y se ven igual sin tener la fuente. **Kerf** = el grosor que el láser «se come» al cortar; importa cuando las piezas deben encajar. **Umbral** = al vectorizar, decide qué es dibujo y qué es fondo.

**Errores comunes:** nombre en piezas sueltas → enciende «Soldar letras» o añade la base. Tamaño distinto → no reescalas al abrir; ya va en mm reales. Letras que se rompen → sube el tamaño o usa «Engrosar trazo». Logo sucio → imagen simple blanco/negro, recorta y ajusta el umbral. Piezas que no encajan → mide el kerf con la galga y pon ese número sin duplicarlo.

## Comparación honesta

| Función | Esta herramienta | single-line-text | Tagify3D | TopoStack / rackcut |
|---|---|---|---|---|
| Nombres cursivos a curvas para corte | ✅ | ❌ (fuentes de una línea para grabado) | ❌ (placas 3D) | ❌ (mapas/paneles) |
| SVG + DXF en mm | ✅ | ✅ | STL | SVG / SVG+STL |
| Modo lote de nombres | ✅ | ✅ (un archivo por nombre) | ❌ | ❌ |
| Vectorizar imagen/logo | ✅ | ❌ | ❌ | ❌ |
| Soldadura de letras en una pieza | ✅ gratis ilimitado | ❌ | ❌ | ❌ |
| Nesting en hoja configurable | ✅ | ❌ | ❌ | parcial |
| Subir fuente propia .ttf/.otf | ✅ local | ❌ | ❌ | ❌ |
| Agujero para colgar / base | ✅ | ❌ | ✅ (loop/agujeros 3D) | ✅ (paneles) |
| Plantillas esfera/letrero/monograma | ✅ | ❌ | ✅ (presets 3D) | ❌ |
| Capas corte/grabado rojo/azul | ✅ | ❌ | ❌ | ✅ (paneles) |
| Backing/offset | ✅ gratis | ❌ | parcial | ❌ |
| PNG 300 dpi + PDF en mm | ✅ | ❌ | ❌ | parcial |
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

Free single-file web tool that generates laser-cutting name SVGs and DXFs at real millimeter size, converted to outlines (paths) for the Google Fonts script faces, with a batch name-list mode with configurable sheet nesting, letter welding into one piece, upload your own .ttf/.otf font locally, hanging hole and base options, templates (Christmas ornament, sign, monogram), red/blue cut/engrave layers, backing offset plate, PNG 300 dpi and exact-mm PDF export, a guided image-to-SVG/DXF vectorizer for logos and silhouettes with a local pre-editor (crop, rotate, brightness/contrast, erase/fill brush, undo), Bradley-Roth adaptive threshold, erosion/dilation morphology, kerf compensation, stencil bridges for floating centers, a loose-island detector for names, cake-topper stick and parametric slotted base, CAM export profiles (LightBurn/RDWorks/xTool/Glowforge/LaserGRBL) with a 20×20 mm witness square, downloadable kerf gauge `k=(100-L)/10` with editable material kerf presets, auto-join of accents/i-j dots, stroke thicken, dual Cutoff+Threshold and alpha handling in the vectorizer, copy-SVG-to-clipboard for LightBurn, a green/yellow/red Cut Traffic Light diagnostic with DXF duplicate removal, CSV batch import, `|` line breaks, max piece width, project .json save/load and URL-hash presets, ES/EN interface, live preview, a price estimator and a WhatsApp order link. Open `index.html` in any browser.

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

## Interfaz y logo 3Dx77

Interfaz estilo Canva aprobado: tema oscuro cálido, acento naranja, pasos Diseña/Ajusta/Descarga, vista previa crema protagonista y botón grande de descarga. Al abrir se carga como ejemplo el logo/modelo 3Dx77 (marco) en la vista previa; se puede quitar con «Quitar modelo» en el paso 1 o reemplazar subiendo tu propio SVG. Enlace visible a [Facebook 3Dx77](https://www.facebook.com/3Dx77print) en encabezado y pie.


## Limitaciones honestas

Herramienta gratuita y sencilla, en desarrollo. No sustituye a programas profesionales como LightBurn ni a servicios especializados: no tiene editor manual de piezas, el nesting es por filas ordenadas por alto (sin encaje de formas irregulares), el diagnóstico de cuellos débiles es aproximado y siempre debes verificar capas, escala y orden en tu programa de corte antes de cortar material bueno. Haz una prueba en retazo primero.
