# Xavier Castro — sitio personal (versión final 4F)

Sitio estático: HTML + CSS + JS, sin instalación ni compilación.

## Estructura
- `index.html`, `journey.html`, `about.html`, `now.html`, `post.html`, `404.html` → páginas.
- `assets/data.js` → **aquí está todo el contenido**: proyectos (textos, galerías) y experiencia del CV.
- `assets/site.js` → menú, pie de página, enlaces de redes (correo, Instagram, TikTok, LinkedIn).
- `assets/style.css` → colores, tipografías y tamaños (los colores están en las primeras líneas).
- `assets/img/` → todas las imágenes.

## Ver el sitio en tu computadora
Haz doble clic en `index.html`.

## Publicar en GitHub Pages
1. Sube TODO el contenido de esta carpeta al repositorio (archivos HTML y la carpeta `assets`).
2. En GitHub: Settings → Pages → Deploy from branch → `main` / root.
3. Espera 1-2 minutos y abre la dirección que GitHub te muestra.

## Agregar o editar un proyecto (`assets/data.js`)
Cada proyecto es un bloque `{ ... }` separado por coma. Campos principales:
- `s` nombre del archivo de portada (sin .jpg) y dirección de la página. Imagen: `assets/img/<s>.jpg`.
- `t` título · `d` fecha (AAAA-MM-DD) · `f` tipo · `c` categoría · `r` minutos de lectura · `sub` subtítulo.
- `client`, `role`, `year`, `tags`, `def` → datos del proyecto.
- `sel:1` → aparece en "Selected work". `feat:1` → es el proyecto destacado del inicio.
- `body` → texto del proyecto entre comillas invertidas (`` ` ``). Un renglón vacío separa párrafos; una línea que empieza con `## ` es un subtítulo.
- `gallery` → lista de fotos: `{"f":"nombre.jpg","c":"Pie de foto"}`. Agrega `"full":1` para ocupar todo el ancho y `"tall":1` para una foto vertical.

Si la página queda en blanco después de editar, casi siempre falta una coma, una comilla o una llave en la línea que modificaste.

## Formulario "Letters"
En `index.html` busca `formspree.io/f/TU_ID` y reemplaza `TU_ID` por el código de tu formulario de Formspree (formspree.io → tu formulario → Integration). Mientras diga `TU_ID`, el botón no envía datos.
