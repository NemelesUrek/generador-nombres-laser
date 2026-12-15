# Competencia web — nombres láser y vectorización (consulta 15 dic 2026)

Nuestra herramienta: gratuita, sin cuenta, en el navegador; nombres cursivos a SVG convertido a curvas y DXF en mm, lote de nombres, agujero/base, ES/EN, precio estimado + WhatsApp, y vectorizador de imagen/logo por umbral (Otsu, simplificación, suavizado) a SVG/DXF. Todo local, nada se sube a un servidor.

## 1. Tabla comparativa

| Herramienta | Gratis / pago (precio público) | Funciones clave | Ventaja frente a nosotros | Desventaja frente a nosotros |
|---|---|---|---|---|
| **WeldWords** (weldmywords.com) | Gratis limitado: 2 exportaciones en lote + 1 individual. Founding Unlimited **$11.99 USD/mes** o pase 12 h **$6 USD** | Soldadura real de letras en una pieza, 2,600+ fuentes o subir la propia, lote 80+ nombres, nesting en hojas, backing layers, editor trace/SVG/DXF, agujeros | Soldadura geométrica verdadera (una sola pieza), nesting, miles de fuentes, corrección de excepciones | De pago tras pocas exportaciones; nosotros gratis ilimitado, con precio/WhatsApp y ES |
| **StencilCut / Text Art Studio** | Gratis, sin cuenta, sin créditos, sin marca de agua | 6 diseños de letrero (script, monograma, arco, boda), puentes stencil, SVG/DXF en mm y 3MF, 300+ fuentes, texto curvo | Diseños de letrero completos, puentes para centros de letras, 3MF | No vectoriza imagen ni lote de nombres con precio; diseños cerrados |
| **MyLaserTools Connected Text** | Gratis ilimitado, sin cuenta | Texto cursivo conectado, SVG + STL/3MF multicolor, grosor/ancho, vertical | STL/3MF para 3D, conexión automática de letras | Sin DXF en mm con lote/precio ni vectorizador de imagen |
| **ArtFont Cursive Name** | 30 créditos gratis (≈3 diseños); packs desde **$5.99 / 600 créditos** | IA dibuja el nombre como lettering único, PNG transparente + SVG conectado | Lettering generado único, no una fuente | De pago por diseño, ~1 min por generación, sin mm/DXF/lote |
| **Vectorizer.AI** | Vista previa gratis ilimitada; descarga **$9.99 USD/mes** ilimitado web; API desde $9.99/50 créditos | Vectorización IA a todo color, SVG/PDF/EPS/DXF/PNG, editor interactivo | Calidad IA en logos/fotos a color muy superior a nuestro umbral | Descarga de pago, sube la imagen a su servidor, sin nombres/precio/mm de taller |
| **Vector Magic** | Vista previa gratis; Online **$9.95 USD/mes** ilimitado; Desktop **$295 USD** único | Trazado automático subpíxel, editor de segmentación, lote y DXF en Desktop | Calidad de trazado y corrección manual de colores/bordes | De pago; DXF solo en Desktop de $295; sin flujo de nombres |
| **Convertio PNG→SVG** | Gratis 10 créditos de conversión/24 h; Lite **$11.99/mes** ($6.99 anual) 1,000 créditos | 300+ formatos, lote, nube | Amplitud de formatos | Trazado básico, límites diarios, sube archivos, sin mm ni limpieza láser |
| **Adobe Express Convert to SVG** | Conversor gratis con cuenta Adobe; Premium **$9.99 USD/mes** | Motor de Illustrator, JPG/PNG hasta 40 MB, solo SVG | Calidad de trazado Adobe gratis | Requiere cuenta, solo SVG, sin DXF/mm/lote, sube la imagen |
| **Canva** | Gratis sin SVG; Pro **$18 USD/mes** o $144/año | Plantillas, fuentes, quitar fondo, SVG en Pro | Ecosistema de diseño y plantillas | SVG de pago, no vectoriza a curvas de corte ni da mm/DXF |
| **Inkscape Trace Bitmap** | Gratis y open source (instalable) | Potrace, centerline, multicolor, control total de nodos | Gratis con calidad Potrace y centerline; editor completo | Hay que instalar y aprender; flujo manual, sin lote de nombres ni precio |
| **LightBurn** | Core **$99 USD** único, Pro **$199 USD** único; prueba 30 días | Diseño + trace + control de máquina, booleanas, nesting (Pro), capas corte/grabado | Todo el flujo hasta la máquina; trace integrado | De pago e instalable; no es generador web de nombres en lote |
| **VCarve Pro / Aspire (Vectric)** | **$699 / $1,995 USD** único | CAD/CAM CNC, nesting, inlays, relieve 3D (Aspire) | Producción CNC profesional | Precio y enfoque CNC, no web ni nombres rápidos |
| **Etsy (generadores/apps)** | Apps HTML de un pago: monogramas **$14.99–19.99**, name puzzle **$18**; archivos sueltos $1–5 | Monogramas split/círculo/vine, puzzles de nombre, diseños listos | Diseños/monogramas muy pulidos, licencia comercial | Pago por app/diseño, sin vectorizador ni lote con precio/WhatsApp |

Fuentes (consulta 15 dic 2026): WeldWords https://weldmywords.com/ · StencilCut https://stencilcut.com/custom-name-sign · MyLaserTools https://www.mylasertools.com/connected-text · ArtFont https://artfont.art/cursive-name-generator · Vectorizer.AI https://vectorizer.ai/pricing · Vector Magic https://vectormagic.com/pricing · LightBurn https://lightburnsoftware.com/pages/which-version-of-lightburn-is-right-for-you · Vectric https://www.vectric.com/llms.txt · Etsy monogramas https://www.etsy.com/listing/4603294042/monogram-svg-maker-app-split-circle-and · Etsy name puzzle https://www.etsy.com/listing/1059456427/custom-name-puzzle-svg-laser-file · Adobe Express https://www.adobe.com/express/entitled · Convertio/Canva/Inkscape vía comparativas dic 2026 citadas en la investigación (precios US de lista; pueden variar por región).

## 2. Funciones de pago que podemos ofrecer gratis, por impacto/esfuerzo en un solo HTML

1. **Soldadura real de letras en una pieza** (lo que cobra WeldWords $11.99/mes): unir contornos que se traslapan y puentear puntos de i/acentos. Impacto altísimo para corte; esfuerzo medio-alto (booleanas de polígonos). Es LA diferenciación.
2. **Nesting en hoja de material** (WeldWords/LightBurn Pro): acomodar el lote en hojas de medida configurable con separación, exportar por hoja. Impacto alto en producción; esfuerzo medio (empaquetado por rectángulos ya casi lo tenemos).
3. **Subir fuente propia** (.ttf/.otf local con opentype.js) y más fuentes Google cursivas: impacto alto, esfuerzo bajo.
4. **Plantillas de letrero/monograma** (StencilCut/Etsy $15–20): marco, arco, monograma split, esfera navideña con nombre. Impacto alto visual; esfuerzo medio.
5. **Capas corte/grabado** (rojo corte, azul grabado) y backing layer/offset del contorno: impacto medio-alto, esfuerzo medio.
6. **Vectorizador multicolor por capas** (2–4 colores por cuantización) y centerline para grabado: impacto medio, esfuerzo medio-alto.
7. **Exportar PNG transparente 300 dpi y PDF en mm** además de SVG/DXF: impacto medio, esfuerzo bajo.
8. **Guardar ajustes/proyectos en el navegador** y enlace compartible con parámetros: impacto medio, esfuerzo bajo.

## 3. Qué no vale la pena copiar

- Vectorización IA a todo color tipo Vectorizer.AI/Vector Magic: requiere servidor/modelos; nuestro nicho es logo/silueta monocromo listo para corte.
- Ecosistema de plantillas/stock tipo Canva/Adobe: imposible de igualar y no es el flujo del taller.
- Control de máquina/CAM tipo LightBurn/VCarve: fuera de alcance de un HTML y ya lo hace su software.
- Cobrar por descarga/créditos: nuestra ventaja es gratis ilimitado sin cuenta y todo local; eso es el gancho de estrellas y compartidos.
- Miles de fuentes con licencia dudosa: mejor pocas fuentes libres bien elegidas + subir la propia.
