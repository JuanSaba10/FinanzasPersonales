# JL Import — Identidad de marca

Archivos fuente del sistema de marca de **JL Import**.

## Qué hay aquí

| Archivo | Qué es |
| --- | --- |
| `Main.dc.html` | Logo principal (isotipo + logotipo + descriptor) |
| `Isotipo.dc.html` | Isotipo solo, para foto de perfil |
| `Horizontal.dc.html` | Versión horizontal |
| `Negativo.dc.html` | Versión para fondos oscuros |
| `Paleta.dc.html` | Paleta de color y tipografía |
| `Reglas.dc.html` | Área de resguardo, tamaños mínimos y usos incorrectos |
| `Aplicaciones.dc.html` | Tarjeta, etiqueta de envío, avatar, sticker, métodos de pago |
| `DirectionA/B/C.dc.html` | Las tres direcciones creativas exploradas |
| `canvas.json` | Disposición de los tableros en el lienzo |
| `jl-import-marca.html` | Lienzo completo, generado a partir de los anteriores |

## Marca

- **Concepto**: el brazo de la L del monograma se convierte en una flecha — envío, movimiento, producto que llega.
- **Descriptor**: «Buena calidad, mejor precio». Acompaña siempre al logo, porque «Import» por sí solo no describe la ropa de segunda mano ni los productos de origen local.

## Paleta

| Color | Hex | Uso |
| --- | --- | --- |
| Azul Tinta | `#12304F` | Principal: fondos, isotipo, titulares |
| Naranja Envío | `#FF6B35` | Acento: precios, botones, la flecha |
| Crema Papel | `#FBF6EC` | Fondo por defecto (nunca blanco puro) |
| Arena | `#E7DFD0` | Separadores, tarjetas, bordes |
| Grafito | `#1A1A18` | Texto largo sobre fondos claros |

## Tipografía

- **Archivo** 800 (ancho 112) — marca y titulares.
- **Manrope** 400/600 — texto, precios, redes.

## Pendientes

- Reemplazar los marcadores entre corchetes: `[Tu nombre]`, `[+51 999 999 999]`, `[@jlimport.pe]`.
- Vectorizar el texto «JL IMPORT» para los archivos finales de imprenta. El isotipo ya es vectorial.
- Los métodos de pago están escritos como texto, no como logos: usar las marcas de Yape, Plin, Visa o Mastercard exige sus archivos oficiales y sus reglas de uso.

## Regenerar el lienzo

```
node <ruta-del-skill-design>/seed-canvas.mjs \
  --template <ruta-del-skill-design>/payload.template.html \
  --out jl-import-marca.html --title "JL Import - Identidad" \
  --artboard Main.dc.html --artboard Isotipo.dc.html --artboard Negativo.dc.html \
  --artboard Horizontal.dc.html --artboard Paleta.dc.html --artboard Reglas.dc.html \
  --artboard Aplicaciones.dc.html --artboard DirectionA.dc.html \
  --artboard DirectionB.dc.html --artboard DirectionC.dc.html \
  --canvas canvas.json
```
