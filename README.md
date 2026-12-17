# Antony Castellanos · AC Barber Club

Web estática (HTML + CSS + JS, sin dependencias ni build) de la barbería de Antony Castellanos, Valencia.

## Estructura
- `index.html`: toda la web (diseño, efecto de la máquina al hacer scroll y reserva por SMS)
- `assets/`: fotos de la barbería (`hero.jpg` es el fondo de la cabecera)
- `CNAME`: dominio personalizado (`antonycastellanos.com`)

## Publicar en GitHub Pages
1. Crea un repositorio nuevo en GitHub y sube **el contenido** de esta carpeta (no la carpeta en sí).
2. En el repositorio: **Settings → Pages → Build and deployment**: Source = *Deploy from a branch*, Branch = `main`, carpeta `/ (root)`.
3. En **Settings → Pages → Custom domain** pon `antonycastellanos.com` y activa *Enforce HTTPS*.
4. En el proveedor del dominio, crea estos registros DNS:
   - 4 registros `A` para `@`: `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
   - 1 registro `CNAME` para `www` apuntando a `TU-USUARIO.github.io`

## Cambios habituales
- **Teléfono de reservas**: variable `PHONE` al final de `index.html`.
- **Precios**: sección «Servicios» de `index.html`.
- **Fotos**: reemplaza los archivos de `assets/` manteniendo el nombre.
