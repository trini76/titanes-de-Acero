# Fotos y videos del sitio

Usa estas rutas para los recursos propios del club:

- Fotografías: `assets/img/` (por ejemplo, `assets/img/hero-equipo.jpg`, `assets/img/jugador-01.jpg` y `assets/img/jersey-titanes.jpg`).
- Videos: `assets/video/` (por ejemplo, `assets/video/presentacion-club.mp4` y `assets/video/presentacion-club.webm`).

En `index.html`, asigna las imágenes con rutas relativas al directorio raíz, como `assets/img/hero-equipo.jpg`. Para incorporar video, usa un elemento `<video controls playsinline preload="metadata" poster="assets/img/portada-video.jpg">` con elementos `<source src="assets/video/presentacion-club.webm" type="video/webm">` y `<source src="assets/video/presentacion-club.mp4" type="video/mp4">`.

No se agregaron imágenes ni videos ficticios: coloca aquí los archivos oficiales y luego cambia las URLs de referencia actuales (Unsplash) por sus rutas locales. Mantén nombres sencillos, en minúsculas y sin espacios para evitar errores de ruta al publicar en Linux/GitHub Pages.
