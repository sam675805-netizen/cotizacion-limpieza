# Calculadora de cotización — Limpieza Brillante (demo)

Cotizador completo: el cliente elige servicios, ajusta cantidades, ve el
estimado al instante y envía la cotización por WhatsApp.
**Demo en vivo:** https://sam675805-netizen.github.io/cotizacion-limpieza/

Todos los datos (negocio, precios, teléfono) son ficticios.

## Qué incluye

- Servicios con búsqueda y categorías (Hogar, Oficina, Especial).
- Cotización viva: agregar/quitar, cantidades, subtotal por línea y total.
- Persistencia de la cotización en el navegador (localStorage).
- Datos del cliente: nombre, fecha preferida, dirección y notas.
- Resumen y envío por WhatsApp con el detalle ya armado.
- Ilustraciones SVG propias por servicio (sin fotos de stock).
- Estados vacíos y diseño mobile-first: un solo `index.html`.

## Editar

Los servicios y precios están en el arreglo `products` dentro de `index.html`.
El número de WhatsApp está en la constante `WA`.

## Tecnología

- Un solo archivo HTML + CSS + JS, sin build.
- Publicado con **GitHub Pages** mediante **GitHub Actions**
  (`.github/workflows/pages.yml`).
- Revisión diaria automática del sitio con Actions programado
  (`.github/workflows/health-check.yml`).
