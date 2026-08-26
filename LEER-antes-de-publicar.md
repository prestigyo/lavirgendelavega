# La Virgen de La Vega — Paquete de PRODUCCIÓN (listo para publicar)

Esta carpeta es el sitio definitivo, indexable, con las imágenes fuera del HTML,
las redirecciones, el sitemap y el robots de producción. NO lleva `noindex`:
en cuanto esté online en el dominio, Google puede indexarlo.

No abras estas páginas con doble clic para verlas (las imágenes usan rutas
`/img/...` que solo funcionan servidas). Para eso está el paquete de PRUEBAS.

## Contenido
```
index.html                                     → home (/)
el-pueblo/alcala-de-la-selva/index.html
el-pueblo/como-llegar/index.html
el-pueblo/santuario-virgen-de-la-vega/index.html
el-tiempo/index.html
webcam/index.html
golf/index.html
golf/torneo-pilusion/index.html
inmobiliaria/index.html
guia-practica/servicios/index.html
diario/index.html
contacto/index.html
aviso-legal/index.html · privacidad/index.html · cookies/index.html
404.html
img/…            imágenes optimizadas (WebP)
_redirects       301 de todas las URLs antiguas (preserva el histórico SEO)
robots.txt       permite rastreo + apunta al sitemap
sitemap.xml      las 15 URLs del sitio
```

## Cómo publicar (Cloudflare Pages + dominio en IONOS)

1. **Sube el sitio a Cloudflare Pages.** Crea un proyecto en Pages y sube esta
   carpeta (o conéctala a un repo de GitHub). El `_redirects` se aplica solo.
2. **Añade el dominio** `lavirgendelavega.es` y `www.lavirgendelavega.es` al
   proyecto de Pages (Custom domains).
3. **Cambia el DNS en IONOS** para que el dominio apunte a Cloudflare
   (lo más limpio: mover los *nameservers* del dominio a Cloudflare). Este es
   el momento del "go-live": a partir de aquí, el dominio sirve la web nueva.
4. **Canonicalización www + https** (2 reglas en Cloudflare → Rules → Redirect
   Rules): forzar `http → https` y `no-www → www`. Colapsa las 4 versiones de
   la home en `https://www.lavirgendelavega.es`.
5. **Search Console:** envía `sitemap.xml` y vigila el informe de Páginas para
   confirmar que los 301 se reconocen y no aparecen 404 con histórico.

Alternativa para una primera prueba pública real: subir esta carpeta a Netlify
(el `_redirects` también funciona allí). Pero el go-live de verdad es con el
dominio en Cloudflare.

## Antes de pulsar el botón — PENDIENTES marcados en el código

Busca `COMPLETAR` / los corchetes `[ ]` y rellena:
- **Páginas legales** (`aviso-legal`, `privacidad`, `cookies`): datos del
  titular — `[TITULAR]`, `[NIF]`, `[DOMICILIO]`, `[EMAIL]`. Conviene que las
  revise un profesional. Son obligatorias por ley.
- **Contacto**: confirma el email (`hola@lavirgendelavega.es` es un ejemplo).
- **Guía de servicios**: nombre del supermercado, la panadería y el cajero.
- **Golf**: green fee y horarios (el teléfono ya está: 606 281 867).

Nada de esto rompe el sitio si se publica, pero conviene cerrarlo pronto.

## Después de publicar (sin prisa)
- Activar analítica sin cookies (Cloudflare Web Analytics) — ver spec SEO.
- Enriquecer fotos y textos de las páginas más escuetas.
- Construir los hubs que faltan: /nieve/ y /naturaleza/ (contenido nuevo, sin
  histórico que perder).
