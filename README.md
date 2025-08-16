# VISEPRO — Starter estático (GitHub Pages)

Sitio estático optimizado para **conversión** (WhatsApp, teléfono, correo), con **SEO on-page**, **Open Graph**, **JSON-LD**, y *hooks* para **GA4** y **Meta Pixel**.

## 1) Edición rápida
- Reemplaza los números de teléfono y WhatsApp en `index.html` (busca `591XXXXXXXX`).
- Cambia correo `ventas@tudominio.com` y `TU-DOMINIO` (Open Graph, JSON-LD, sitemap).
- Opcional: coloca tu **GA4 ID** (`window.GA4_ID`) y **Meta Pixel ID** (`window.FB_PIXEL_ID`) en `index.html`.
- Paleta de color en `assets/css/style.css` (`:rootEllipsis`).
- Tipografías: **Montserrat** (headings) y **Inter** (cuerpo).

## 2) Publicar gratis en GitHub Pages
1. Crea un repositorio nuevo (p.ej. `visepro-site`).
2. Sube todos los archivos de esta carpeta al repositorio (raíz).
3. Ve a **Settings → Pages**.
4. En **Build and deployment**, elige **Deploy from a branch**.
5. **Branch:** `main` — **Folder:** `/root` — **Save`**.
6. Tu sitio quedará en `https://TU-USUARIO.github.io/visepro-site/`.

> Para usar **dominio propio**: Configura **Pages → Custom domain** y agrega registro **CNAME** en tu DNS (guía de GitHub).

## 3) Eventos y medición
- Los botones con `data-track` enviarán eventos a GA4 (`gtag('event', ...)`) y Meta (`fbq('trackCustom', ...)`) si los scripts están activos.
- Recomendado: crear eventos de conversión en GA4/Meta (clic WhatsApp, Teléfono, Correo).

## 4) Accesibilidad y performance
- Contraste AA/AAA, componentes responsivos.
- Imágenes: usa **WebP** o **AVIF** y actualiza `og-image.jpg`.
- Core Web Vitals: CSS sencillo, fuentes con `display=swap`.

## 5) Estructura
```
/assets/css/style.css
/assets/js/main.js
/assets/img/placeholder.svg
index.html
robots.txt
sitemap.xml
```

## 6) Próximos pasos sugeridos
- Añadir páginas por industria o servicio si lo necesitas (duplicar secciones).
- Incluir casos reales y logos de clientes.
- Activar **Search Console** para indexación.
