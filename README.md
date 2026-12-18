# Novena de Aguinaldos · 16 al 24 de diciembre

La Novena de Aguinaldos completa en una sola página: oración para todos los días,
las nueve consideraciones, los gozos cantados, villancicos, peticiones y progreso.
Todo el texto es la versión tradicional de fray Fernando de Jesús Larrea (1743)
con los gozos de la Madre María Ignacia — obra de dominio público.

## Qué incluye

- **Rezado guiado** de 8 momentos por noche, con cuentas para los Gloria, Avemarías y Padrenuestros.
- **Los nueve días** con consideración completa, reflexión corta y propósito del día.
- **Gozos cantados** con ritmo ajustable y coro resaltado para que responda toda la mesa.
- **Villancicos** con letras, pandereta sonora (Web Audio) y «Noche de paz» en caja de música.
- **Peticiones** que se insertan dentro de la oración final de cada noche.
- **Progreso**: días rezados, racha, velas encendidas y exportación/imprimir.
- **PWA**: se instala como app y funciona sin internet.
- Tres ambientes (Noche de Belén, Atardecer de Adviento, Amanecer de Navidad),
  ajustes de lectura, nieve, narración por voz y sonido ambiental.

Todo se guarda solo en el navegador del dispositivo (localStorage). Sin cuentas, sin servidores.

## Estructura

```
index.html             Aplicación completa (HTML + CSS + JS, sin dependencias de build)
manifest.webmanifest   Manifest PWA
sw.js                  Service worker (offline)
vercel.json            Cabeceras y caché para Vercel
og-image.png           Tarjeta para WhatsApp / redes sociales
icons/                 Iconos PWA (192, 512 y maskable)
```

## Desarrollo local

Es un sitio estático, cualquier servidor de archivos sirve:

```bash
python3 -m http.server 3000
# o
npx serve .
```

## Desplegar en Vercel

**Opción 1 — con Git (recomendada):** sube este contenido a un repositorio de
GitHub e importa el repo en Vercel (o conecta el proyecto con la app de Vercel
para GitHub). No necesita build: Vercel lo detecta como sitio estático.

**Opción 2 — CLI:**

```bash
npm i -g vercel
vercel        # vista previa
vercel --prod # producción
```

### Nota sobre la imagen social

`og-image.png` está referenciada con ruta relativa en `index.html`. Cuando el
sitio esté en su dominio final, conviene poner la URL absoluta
(`https://TU-DOMINIO/og-image.png`) en las etiquetas `og:image` y
`twitter:image` para que WhatsApp y otros rastreadores la lean al 100%.

## Textos y licencia

Los textos de la novena son de dominio público. El código de esta página puede
usarse y modificarse libremente. Tipografías vía [Fontsource](https://fontsource.org)
(Cormorant Garamond y Outfit, licencias SIL OFL).
