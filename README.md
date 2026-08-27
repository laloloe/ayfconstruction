# AYF Residential Construction LLC — ayfconstruction.com

One-page static website for AYF Residential Construction LLC (El Paso, Texas).

## Stack

100% static. No framework, no build step, no dependencies.

- `index.html` — the entire site (HTML + embedded CSS + ~20 lines of JS)
- `CNAME` — custom domain for GitHub Pages (`ayfconstruction.com`)
- `.nojekyll` — serve files as-is, no Jekyll processing
- `images/` — fleet photos (`trailer-1.jpg`, `trailer-2.jpg`, `truck-1.jpg`)

No analytics, no cookies, no third-party scripts. The only external request is
Google Fonts (Archivo / Archivo Black).

## Fleet photos

The FLEET section is hidden by default and reveals itself only if at least one
of the three photos in `images/` actually loads. Drop the JPGs in `images/`
with the exact filenames above and the section appears; remove them and the
layout closes up cleanly.

## Local preview

    python3 -m http.server 8000

Then open http://localhost:8000

## Deploy

GitHub Pages, `main` branch, root folder, custom domain `ayfconstruction.com`,
Enforce HTTPS enabled once the certificate is issued.
