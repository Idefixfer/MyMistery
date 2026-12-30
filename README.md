# MyMystery

Consola portátil de juegos de misterio en grupo por WhatsApp basada en tarjetas `.json` (estilo cartucho).

## Archivos incluidos
- `index.html`: aplicación principal de **MyMystery v0.6** (arranque en blanco, carga de tarjetas `.json`, pegado de JSON desde el portapapeles, generador de prompt para nuevas historias, reparto por WhatsApp, pistas, buzón silencioso con palabras ocultas para el culpable y votación).
- `el-zafiro-de-medianoche-v0.6.json`: tarjeta de ejemplo lista para cargar.
- `manifest.json` y `sw.js`: soporte PWA y caché *network-first* para GitHub Pages.
- `icon-192.png` y `icon-512.png`: iconos de la aplicación.

## Publicación en GitHub Pages
1. Sube estos archivos sueltos a la raíz de un repositorio público en GitHub (por ejemplo `mymystery`).
2. Entra en **Settings > Pages**, elige la rama `main` y carpeta `/ (root)`, y guarda.
3. Abre la URL `https://<tu-usuario>.github.io/<nombre-del-repo>/`.
