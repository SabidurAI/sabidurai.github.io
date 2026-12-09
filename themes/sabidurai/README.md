# Tema sabidurAI (Hugo)

Tema del sitio sabidurai.co, hecho a partir del manual de marca (`BRAND.md` y `DESIGN.md` en esta carpeta).

## Cómo aplica el manual

| Regla del manual | En el tema |
|---|---|
| Fondo claro + logo a color es la opción preferida | Todas las páginas interiores: fondo blanco, logo horizontal a color |
| Fondo oscuro + logo blanco | Portada y pie de página, sobre Azul sabidurAI (#333F4F) |
| Rojo con mesura, como punto de luz | Solo el búho de la portada, la rayita de los antetítulos, el subrayado al pasar el cursor y el foco del teclado. Nunca de fondo grande |
| Colores al 100 %, matices de 80/60/40/20 % solo de apoyo | Variables `--azul-80`… `--azul-20` para bordes y textos secundarios (`assets/css/main.css`) |
| Work Sans: títulos, subtítulos y texto | Toda la interfaz y el texto (Regular, Medium, Bold e itálicas) |
| DM Serif Text: solo textos cortos y citas | Titular de la portada, los tres lugares del archivo, el llamado final y las citas (`>`) |
| Logo horizontal nunca menor a 282 × 40 px | El encabezado lo muestra a 300 px (282 px en pantallas angostas) |
| Símbolo nunca menor a 144 px | El búho de la portada mide entre 144 y 230 px; se oculta en el celular en vez de achicarse. La única excepción es el favicon |

Gelica solo está en el logo, que va como SVG, así que no hace falta cargar esa fuente.

## Logos

`static/logos/` tiene versiones recortadas (sin el margen de los originales): `horizontal*.svg`, `vertical-*.svg` y el búho solo, `simbolo*.svg`. Los archivos originales están en `static/logos/fuente/`.

## Qué se configura sin tocar el tema

Todo está en `hugo.toml`, en la raíz del sitio:

- **Menús**: `menus.principal` (encabezado), y `menus.estudio`, `menus.trabajo` y `menus.archivo` (pie).
- **Portada**: `params.portada`: titular, texto, botones, proyectos destacados y su orden, los tres lugares del archivo y el llamado final. El texto central de la portada es `pages/que.md`.
- **Antetítulos** (la línea pequeña sobre cada título): `params.antetitulos`.
- **Listas de entradas** en la casa, las nubes, el laboratorio y entradas (reemplazan los bloques `[visual_portfolio]` de WordPress, que ya no funcionan): `params.listados`.
- **Direcciones viejas**: `params.redirecciones` corrige los enlaces del contenido. La carpeta `static/` (en la raíz) redirige a quien llegue desde afuera.
- **Aviso en las entradas de 2020–2021**: `params.aviso_archivo`.
- **Nombres de etiquetas**: `params.etiquetas`.

## Plantillas

- `layouts/home.html`: portada
- `layouts/page.html`: páginas, entradas y proyectos
- `layouts/list.html`: proyectos, etiquetas y categorías
- `layouts/_markup/render-link.html`: vuelve relativos los enlaces a https://sabidurai.co/

Requiere Hugo 0.146 o posterior.
