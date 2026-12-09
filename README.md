# Emplanet Studios — Sitio web

Rediseño completo del single page de Emplanet Studios (estética "Cinematic Neon").

## Archivos

- `index.html` — sitio completo (CSS y JS embebidos, sin dependencias de build).
- `robots.txt` — indexación abierta.
- `assets/logo.png` — logo principal (héroe y favicon).
- `assets/logo-horizontal.png` — logotipo para el pie de página.
- `assets/icon-desarrollo.png` — icono del servicio de desarrollo web.
- `Emplanet Studios - Servicios de Edición Profesional.bak.html` — versión anterior respaldada.

## Publicación

Sube a tu hosting (GitHub Pages, Netlify, Vercel…) el `index.html`, el `robots.txt` y la carpeta `assets/`.
No requiere servidor ni backend: el formulario abre el cliente de correo del visitante.

## Pendientes por rellenar

1. **Precios** de los dos paquetes: busca `$___` en `index.html`.
2. **Métricas** del héroe (`+120`, `48–72 h`, `100%`) y años de experiencia.
3. **Showreel real**: reemplaza el botón `#openReel` por tu video o embed (Vimeo/YouTube) y actualiza el modal.
4. **Página de aviso de privacidad** si quieres enlazarla desde el checkbox del formulario.

## Portafolio web

El servicio de Desarrollo Web enlaza al portafolio **https://www.rocasoftwaresolutions.workers.dev/** desde la tarjeta del servicio y desde la sección Showreel.

## Contacto configurado

- emplanet.studios@gmail.com
- rocasoftwaresolutions@gmail.com
- WhatsApp: +52 55 23 34 88 08 (`https://wa.me/525523348808`)

El formulario envía a ambos correos mediante `mailto:`.

## Auditoría Lighthouse (local)

Accesibilidad 100 · Buenas prácticas 100 · SEO 83 (la única alerta es `robots.txt` bajo `file://`; desaparece al publicar en un dominio con el archivo incluido).
