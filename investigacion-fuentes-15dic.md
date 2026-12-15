# Investigación con fuentes — 15 dic 2026

Consultado en fuentes primarias/oficiales, no de memoria.

## LightBurn (docs oficiales)
- Capas por color = operaciones; orden de arriba abajo; grabar/marcar antes de cortar porque las piezas se mueven. https://docs.lightburnsoftware.com/2.0/Reference/CutsLayersWindow/
- Kerf Offset solo en formas cerradas, positivo hacia afuera, no modifica la geometría; no duplicar compensación. https://docs.lightburnsoftware.com/2.0/Reference/CutSettingsEditor/LineMode/
- Guía de kerf con prueba Vernier. https://docs.lightburnsoftware.com/2.1/Guides/Test-KerfOffset/

## RDWorks / Ruida
- Capas por color, orden superior a inferior, grabar primero y cortar al final; hoja de referencia con Output=No o fuera del archivo. Fuentes: Thunder Laser y LaserNest (guías de taller, no manual oficial Ruida accesible).

## WeldWords (página de pago, precios consultados)
- $11.99/mes o $6 pase 12 h, 2 exportaciones lote + 1 individual gratis. Funciones que ellos destacan: soldadura real, tamaño exacto, correcciones individuales, nesting con rotación, weak necks, capas corte/score/grabado. https://weldmywords.com/pricing
- Reconocimiento honesto: su nesting rota y corrige piezas individualmente; esta herramienta no.

## Nesting open source
- SVGnest: NFP + algoritmo genético, rotaciones, part-in-part; CPU intensivo. https://github.com/Jack000/SVGnest
- sparrow/jagua-rs: estado del arte irregular, Rust. No viable incrustar simple en un HTML único sin WASM pesado.
- Mejora viable aplicada: filas ordenadas por alto descendente (shelf first-fit decreasing height), sin rotación.

## Cuellos débiles
- Definición medial-axis: cuello = mínimo local del radio inscrito. Nuestra aproximación: distancia mínima vértice-arista no adyacente. Probada: pieza en L con cuello 2 mm reporta 2 (antes 50 por caja envolvente). Sigue siendo aproximación, no eje medial exacto.

## Cambios v8 aplicados
1. Score verde #00a000 desplazado hacia adentro (escala 0.98), separado del grabado azul y sin duplicar el contorno de corte.
2. Rectángulo de hoja fuera del SVG de corte.
3. Cuello débil por distancia real, no caja envolvente.
4. Nesting por filas ordenadas por alto.
5. README sin comparaciones arrogantes + sección de limitaciones honestas.

## No probado
Importación real en LightBurn/RDWorks, corte físico, navegador móvil real.
