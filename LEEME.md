# Tu D'Esquite — sitio web (tudesquite.com)

Sitio estático: no requiere servidor, base de datos ni pagos. Se monta gratis en minutos.

## Archivos
- `index.html` — el sitio completo (HTML, CSS y JS en un solo archivo, sin librerías)
- `404.html` — página de error
- `robots.txt`, `sitemap.xml` — SEO
- `favicon.svg`, `apple-touch-icon.png`, `icon-512.png`, `site.webmanifest` — íconos
- `og-image.png` — imagen al compartir en WhatsApp, Facebook, X
- `_headers` — seguridad y caché (Netlify y Cloudflare Pages lo leen solos)

## Opción 1 (la más fácil): Netlify Drop — 2 minutos
1. Entra a https://app.netlify.com/drop
2. Arrastra la carpeta completa `tudesquite`.
3. Crea cuenta gratis para conservarlo.
4. Site settings → Domain management → Add domain → `tudesquite.com`.
5. En tu proveedor de dominio, apunta los DNS como te indique Netlify. El HTTPS se activa solo.

## Opción 2: Cloudflare Pages (recomendada si el dominio está en Cloudflare)
1. https://dash.cloudflare.com → Workers & Pages → Create → Pages → Upload assets.
2. Sube la carpeta. Luego Custom domains → `tudesquite.com`.

## Opción 3: GitHub Pages
1. Crea un repositorio, sube los archivos a la raíz.
2. Settings → Pages → Deploy from branch `main` / root.
3. Custom domain: `tudesquite.com`.

## Después de publicar (SEO)
1. Google Search Console (https://search.google.com/search-console): agrega `tudesquite.com`, verifica y envía `https://tudesquite.com/sitemap.xml`.
2. Crea el Perfil de Negocio en Google (Google Maps) con el mismo teléfono y la URL.
3. Prueba datos estructurados: https://search.google.com/test/rich-results
4. Prueba velocidad: https://pagespeed.web.dev

## Qué revisar/editar antes de publicar
- **Dominio**: se asumió `tudesquite.com`. Si es otro, reemplázalo en index.html, robots.txt y sitemap.xml.
- **Mascota**: el elote dibujado es genérico; cámbialo por la mascota oficial (símbolo `#elote` en index.html o una imagen .webp).
- **4 pasos**: confirma que el texto coincida con la etiqueta del vaso.
- **Redes**: confirma los usuarios de Instagram/Facebook/TikTok (`tudesquite`).
- **Origen**: el pie dice "Hecho en Hidalgo"; ajústalo si es necesario.
- **Fotos reales** del vaso preparado: súmalas en .webp con `alt` descriptivo.
