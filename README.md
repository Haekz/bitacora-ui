# Bitácora de interfaz

Laboratorio personal de UI/UX con demos en vivo: identidad propia vs. web genérica, radio concéntrico, microinteracciones y transiciones, menús, leyes de Fitts/Hick/Doherty, catálogo de efectos, método de documentación para programar con IA y checklists antes de publicar (pulido visual + técnico/SEO).

Es un sitio **estático**: un solo `index.html`, sin dependencias ni build. Tiene buscador interno con `Ctrl` + `K`.

## Archivos

| Archivo | Para qué sirve |
|---|---|
| `index.html` | La bitácora completa (HTML + CSS + JS), versión base |
| `variantes/uiverse.html` | Misma bitácora con componentes táctiles estilo Uiverse (CSS puro) |
| `variantes/watermelon.html` | Misma bitácora con estética de app estilo Watermelon UI y movimiento con resorte estilo 60fps |
| `404.html` | Página de error propia; GitHub Pages la usa sola |
| `og-image.png` | Imagen de vista previa al compartir (1200×630) |
| `robots.txt` y `sitemap.xml` | Indexación en buscadores |
| `PROMPTS.md` | Cómo pedir ampliaciones y variantes por arquetipo |

## Verlo en local

```bash
cd bitacora-ui
python -m http.server 8000
# abrir http://localhost:8000
```

## Publicarlo gratis en GitHub Pages

1. Crea un repositorio **público** llamado `bitacora-ui` en tu cuenta `Haekz`.
2. Sube los archivos:
   ```bash
   git init
   git add .
   git commit -m "Bitácora de interfaz: primera versión"
   git branch -M main
   git remote add origin https://github.com/Haekz/bitacora-ui.git
   git push -u origin main
   ```
3. En el repo: **Settings → Pages → Source: Deploy from a branch → main / (root) → Save**.
4. En 1–2 minutos queda en `https://haekz.github.io/bitacora-ui/`.

Las URL de Open Graph, `canonical`, `robots.txt`, `sitemap.xml` y el botón de `404.html` ya apuntan a esa dirección. **Si el repo tiene otro nombre**, reemplaza `bitacora-ui` en esos archivos.

Nota: en una página de proyecto (`usuario.github.io/repo`), los buscadores leen `robots.txt` solo desde la raíz del dominio. Para que el sitemap cuente, envíalo a mano en Google Search Console.

## Antes de compartirlo en LinkedIn

- Pega la URL en el inspector de publicaciones de LinkedIn para comprobar la imagen de vista previa.
- Mide el LCP con PageSpeed Insights (meta: menos de 2,5 s).
- Recorre los dos checklists del final de la página.

## Alternativa: Cloudflare Pages

Cloudflare → Workers & Pages → Create → Pages → conectar el repo de GitHub. Sin comando de build, carpeta de salida `/`. Queda en `bitacora-ui.pages.dev` (en ese caso, cambia las URL y el enlace de `404.html` a `/`).

## Versiones

Las variantes se generan desde `index.html`: comparten contenido y solo agregan su capa de estilos y animación al final del `<style>` y del `<body>`. Si cambias el contenido de la base, pide regenerar las variantes para que sigan iguales.

## Cómo agregar una demo nueva

Copia un bloque `<article class="demo">…</article>` dentro de la sección que corresponda, escribe su CSS en la sección 4 del `<style>` y su JS al final del `<script>`. Usa siempre las variables (`--accent`, `--r`, `--r-in`, `--line`…) para que funcione con todos los arquetipos y con el modo oscuro. El buscador `Ctrl` + `K` la indexa sola a partir de su `<h3>`.
