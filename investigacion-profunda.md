# Investigación profunda: precisión, editor y puentes (15 dic 2026)

Notas de la revisión de 16 fuentes para mejorar el vectorizador y la precisión
láser de la herramienta. Sin copiar código de ninguna: algoritmos estándar
implementados por cuenta propia.

## Fuentes consultadas

1. **Potrace** (man page oficial): `turdsize` suprime manchas de hasta N px;
   `alphamax` 0 = polígono, 1 = defecto, >4/3 sin esquinas; `opttolerance`
   0.2 defecto, mayor = menos segmentos y menos precisión; `blacklevel` es el
   umbral. https://potrace.sourceforge.net/potrace.1.html
2. **pypotrace / API**: mismos parámetros; `turnpolicy` resuelve ambigüedades
   de descomposición. https://pythonhosted.org/pypotrace/ref.html
3. **ImageTracerJS** (README): `ltres/qtres` tolerancia de error línea/curva,
   `pathomit` descarta caminos cortos (ruido), `blurradius/blurdelta` blur
   gaussiano selectivo, `roundcoords` redondeo de coordenadas, presets
   curvy/sharp/detailed/smoothed. https://raw.githubusercontent.com/EusthEnoptEron/imagetracerjs/master/README.md
4. **Inkscape Trace Bitmap** (guía GetSVG): brightness cutoff para logos,
   speckles ignora marcas pequeñas, smooth corners redondea, optimize quita
   nodos; umbral alto engrosa trazos. https://getsvg.app/guides/inkscape-trace-bitmap
5. **Inkscape Trace Bitmap** (guía Plotcaster): PNG mejor que JPG (el JPG deja
   motas), subir speckles en JPG, invertir si arte claro sobre fondo oscuro.
   https://www.plotcaster.com/learn/inkscape-trace-bitmap/
6. **LightBurn Trace Image** (docs oficiales 2.3): rango de brillo
   cutoff–threshold, modo contraste (sketch trace) para fotos con luz desigual,
   ignore less than, smoothness 0–1.33, optimize 0.2 defecto.
   https://docs.lightburnsoftware.com/2.3/Reference/TraceImage/
7. **LightBurn Kerf** (docs oficiales): kerf offset solo en formas cerradas,
   positivo expande el borde, negativo lo encoge, en huecos se invierte la
   dirección, no modifica el arte; medir con test vernier.
   https://docs.lightburnsoftware.com/2.1/Guides/Test-KerfOffset/
8. **LightBurn Line Mode** (docs): kerf offset, tabs/bridges, lead in/out.
   https://docs.lightburnsoftware.com/1.7/Reference/CutSettingsEditor/LineMode/
9. **autotrace** (man page): centerline vs outline, despeckle level/tightness,
   corner thresholds, error threshold, color-count.
   https://manpages.debian.org/unstable/autotrace/autotrace.1.en.html
10. **Vectorizer.AI** (reseña verificada dic 2026): ajuste de formas completas
    (círculos, estrellas), pre-recorte, edición de regiones, presets de corte
    para LightBurn; descarga $9.99/mes, vista previa gratis.
    https://www.revoyant.com/product/vectorizer-ai
11. **Vector Magic** (precios oficiales): editor de segmentación para corregir
    a mano antes de descargar, precisión sub-píxel; online $9.95/mes, desktop
    $295 con DXF y lote. https://vectormagic.com/pricing
12. **WeldWords**: soldadura real, detección de cuellos débiles, puentes para
    acentos/puntos, nesting, capas corte/grabado; $11.99/mes tras 3
    exportaciones gratis. https://weldmywords.com/
13. **StencilCut Auto-Bridge**: puentes automáticos con ancho proporcional,
    verificación de conectividad, aviso de islas; gratis en navegador.
    https://stencilcut.com/auto-bridge-svg
14. **KerfProof, puentes stencil**: isla = contorno nivel 2 dentro de un
    hueco; puente por el camino recto más corto, 2.5 mm; puente más ancho
    que el kerf, 1–3 mm en lámina fina. https://kerfproof.com/guides/stencil-bridges-floating-islands
15. **ArQuipu, stencil que no se desarma**: puente en el tramo más estrecho,
    recto horizontal/vertical, lejos de curvas cerradas; dos puentes opuestos
    en islas grandes. https://www.arquipu.com/en/technical-guides/how-to-make-a-stencil-that-does-not-fall-apart
16. **MyLaserTools**: generadores paramétricos gratis en navegador, lote en
    hoja o ZIP, STL/3MF; ganan en catálogo, no en vectorizado.
    https://www.mylasertools.com/
17. **Glowforge/xTool/LightBurn, tamaño SVG**: sin unidades físicas se asume
    96 dpi (Illustrator 72 → entra 3/4); declarar width/height en mm con
    viewBox igual = 1 unidad = 1 mm; verificar dimensión tras importar.
    https://meshcast.app/laser/guides/svg-wrong-size-laser-software
18. **Checklist de archivo láser (Printara)**: cuadrado de prueba 20 mm,
    kerf = 20 − medida, offset = kerf/2; al menos 1 mm entre piezas.
    https://printara.co/blog/laser-cut-file-checklist-kerf-thickness-cut-score-engrave
19. **Detalle mínimo (guías de taller)**: líneas de corte separadas ≥1 mm en
    madera/acrílico, puentes 1–2 mm, detalle práctico mínimo 0.5–1 mm,
    texto legible 6–10 mm. https://www.svgvector.com/svg-for-laser-cutting.html
20. **Preparar archivos láser (wiki nadinmacht)**: texto a curvas, borrar
    duplicados, formas abiertas, cortar interiores primero, kerf con cuadrado
    de 20 mm y offset mitad. https://wiki.nadinmacht.de/en/laser/software/prepare-laser-files/

## Conclusiones aplicadas

- **Editor previo** (lo que Vector Magic/Vectorizer.AI cobran como edición de
  segmentación/pre-recorte): recorte, rotación, brillo/contraste y pincel
  blanco/negro con deshacer, todo local. Recortar al logo es el consejo nº 1
  en todas las guías porque el ancho en mm incluye el margen vacío.
- **Kerf**: compensar en el archivo con offset ±kerf/2 (exterior expande,
  huecos encogen), como hace LightBurn en capa; aquí opcional y con aviso de
  no duplicar si ya se compensa en LightBurn. Valores típicos 0.1–0.2 mm en
  CO₂ con MDF/acrílico 3 mm.
- **Precisión**: tolerancia de aplanado Bézier configurable (equivalente a
  opttolerance/ltres), redondeo de coordenadas a 0.001 mm (roundcoords),
  aviso de detalles menores que X mm (regla práctica 0.5–1 mm) y verificación
  de dimensiones reales de salida antes de descargar.
- **Puentes**: detectar islas (contornos dentro de huecos y piezas flotantes
  como el punto de la i en modo stencil) y unir con puente recto de ancho
  configurable (defecto 2 mm, mínimo útil ~1.5 mm en madera/acrílico) por el
  camino más corto, restando la tira del hueco con polygon-clipping.
- **No copiar**: vectorización IA a color con servidor, ajuste de formas
  completas tipo Vectorizer.AI (fuera de alcance en un HTML), control de
  máquina. Nuestro gancho sigue: gratis ilimitado, sin cuenta, todo local.

## Añadido tras consulta a Gemini (Neon Alto)

Coincidió con lo ya hecho (RDP+Chaikin, blur, Otsu, weld, nesting, fuente
propia, offset/capas). Lo nuevo viable se implementó: umbral adaptativo
Bradley-Roth para fotos con sombras, morfología erosión/dilatación antes de
trazar, detector visual de islas en nombres (rojo en vista previa + aviso),
cake topper con palito y base ranurada paramétrica (espesor + kerf).

## Lista priorizada del Deep Research de Gemini y qué se aplicó (15 dic 2026)

**P0 aplicado:**
- Perfiles CAM LightBurn/RDWorks/xTool/Glowforge/LaserGRBL/genérico: colores
  corte/grabado, capas y colores DXF, formato recomendado y avisos (Glowforge
  SVG/PDF no DXF; RDWorks DXF; no duplicar kerf con LightBurn).
- Cuadro testigo 20×20 mm opcional en exportaciones de nombre y vectorizador.
- Galga de kerf descargable SVG/DXF: 10 cuadrados 10×10, `k=(100-L)/10`.
- Perfiles de kerf diodo/CO₂ × MDF/acrílico/triplay como presets editables
  (valores de partida, no garantía: medir con la galga).
- Auto-unión de acentos/puntos i/j por desplazamiento hasta solape mínimo +
  Thicken configurable en mm.
- Doble umbral Cutoff+Threshold y canal alfa configurable en vectorizador.

**P1 aplicado:**
- «Copiar SVG para LightBurn» con cascada Clipboard API → execCommand →
  descarga.
- Semáforo de Corte verde/amarillo/rojo: islas, uniones <1.5 mm aprox.
  (distancia entre cajas de componentes, no medición exacta de cuello),
  duplicados, nodos y detalles pequeños.
- DXF sin contornos duplicados ni vértices repetidos/cierre duplicado.

**P2 aplicado:**
- Lote CSV/pegar lista (primera columna), `|` = salto de línea en el nombre,
  ancho máximo por pieza con auto-escala.
- Guardar/cargar proyecto .json y presets por URL hash `#preset=…`.

**No implementado, a propósito:** Potrace completo (ajuste Bézier óptimo) ni
nesting irregular por forma: no se pueden verificar bien en este alcance; se
mantiene trazado de contornos refinado (RDP+Chaikin) y nesting por filas en
hojas. La auto-unión mueve la pieza pequeña: en fuentes donde el acento ya
toca la letra no hace nada, y conviene revisar la vista previa.
