# Orquídea Roja — landing HTML

Sitio estático sin instalación, dependencias ni servicios externos. Abrí `index.html` en el navegador o subí el contenido completo de esta carpeta a tu hosting. Todos los recursos son locales. No se publicó en Internet.

## Contenido

- Seis tratamientos, tarifa de ARS $25.000 por tratamiento y atención en Posadas, Misiones.
- Reserva, consulta de ubicación y consultas de servicios por WhatsApp: +54 9 376 4291161.
- Diseño responsive, preguntas desplegables nativas, navegación por teclado y soporte para movimiento reducido.
- El folleto original se conserva en `assets/folleto-masajes-posadas.png`.

## SEO incluido

Idioma español de Argentina, título y descripción, jerarquía de encabezados, contenido local, textos alternativos, Open Graph, tarjeta de Twitter, favicon, robots.txt y datos estructurados JSON-LD de tipo DaySpa con servicios y ofertas.

## Al conectar un dominio

Dirección confirmada: C. 145 6965, N3303 Posadas, Misiones. Horarios a convenir, con turno previo. La dirección se incluye en los datos estructurados; no se declaran horarios fijos porque se coordinan por WhatsApp. No se inventó un dominio ni reseñas. Para completar la configuración de producción:

1. Agregar en `<head>` de `index.html` una etiqueta `link rel="canonical"` con la URL HTTPS definitiva y una etiqueta `meta property="og:url"` con esa misma URL.
2. Cambiar el valor de `og:image` a la URL HTTPS absoluta del folleto alojado. Agregar esa URL como `image` y el dominio como `url` en el JSON-LD.
3. Crear `sitemap.xml` con la URL canónica final y añadir `Sitemap: URL-ABSOLUTA-DEL-SITEMAP` en `robots.txt`.
4. Crear o actualizar el Perfil de Empresa de Google y mantener nombre, teléfono y ubicación coherentes. Si se establecen horarios fijos, agregarlos al sitio y a sus datos estructurados.
5. Verificar la propiedad en Google Search Console y enviar el sitemap. La indexación y los resultados enriquecidos dependen de Google.

Para cambiar el precio, actualizar los textos visibles y las seis ofertas del JSON-LD. La duración de las sesiones y los medios de pago se consultan por WhatsApp.
