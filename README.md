# thumbor.org (website)

Source code for the **official Thumbor website**: <https://thumbor.org/>  
This repository contains **static pages** (HTML/CSS/JS), image assets, and an optional **NGINX configuration** for serving the site locally.  
It is **not** the source code of the Thumbor image service itself.

## Thumbor vs thumbor.org

It’s important to note that **this repository hosts the website**, not the Thumbor image processing service itself.  

| Project | Description | Repository | Documentation |
|----------|--------------|-------------|----------------|
| **Thumbor** | The open-source **image service written in Python**. It performs smart cropping, resizing, filters, and more. | [github.com/thumbor/thumbor](https://github.com/thumbor/thumbor) | [thumbor.readthedocs.io](https://thumbor.readthedocs.io/en/latest/) |
| **thumbor.org** | The **official static website** for the Thumbor project. It showcases what Thumbor does, who uses it, and links to documentation. | [github.com/thumbor/thumbor-org](https://github.com/thumbor/thumbor-org) | [thumbor.org](https://thumbor.org) |

This repository only contains the website’s static files (HTML, CSS, JavaScript, and assets).  
All technical installation, configuration, and usage details for the Thumbor service are documented in the [Thumbor repository](https://github.com/thumbor/thumbor) and its [official documentation](https://thumbor.readthedocs.io/en/latest/).

## Project structure

```
.
├─ index.html                 # Home page
├─ testimonials/
│  └─ index.html              # Testimonials and companies using Thumbor
├─ assets/
│  ├─ images/                 # Logos, illustrations, and sample images
│  ├─ styles/                 # SCSS source files
│  ├─ css/                    # Compiled/minified CSS served to users
│  └─ scripts/                # JavaScript (minified bundle and polyfills)
├─ .github/
│  └─ ISSUE_TEMPLATE/
│     └─ TESTIMONIALS.yaml    # Template to submit new testimonials
├─ nginx.conf                 # NGINX config to serve locally (port 8888)
├─ CNAME                      # Domain used by GitHub Pages
└─ favicon.ico
```

## Running locally
You can preview the website locally using any static server:

### Option 1 — Simple HTTP server (Python)
```bash
python3 -m http.server 8000
# open http://localhost:8000
```

### Option 2 — Docker + NGINX
```bash
docker run --rm -p 8888:8888   -v "$PWD":/usr/share/nginx/html:ro   -v "$PWD/nginx.conf":/etc/nginx/nginx.conf:ro   nginx:alpine
# open http://localhost:8888
```

> This is a static website — no build tools are required to view it.

## Styles (SCSS → CSS)

Source styles are stored in `assets/styles/` (SCSS).  
The compiled and minified CSS is served from `assets/css/`.

If you edit SCSS files, recompile the CSS using **Dart Sass** or any compatible compiler:

```bash
sass assets/styles/all.scss assets/css/all.min.css --style=compressed
```

> Direct edits to `assets/css/all.min.css` are possible but maintaining SCSS as the source of truth is preferred.

## Testimonials

Want to add or update a testimonial?

- Open an **issue** using `.github/ISSUE_TEMPLATE/TESTIMONIALS.yaml`,  
  **or**
- Submit a **PR** updating `testimonials/index.html` (add the company name, link, and logo in `assets/images/`).

## Contribution guidelines

- **Accessibility**: always include `alt` attributes for images, proper heading hierarchy (`h1`–`h3`), and keep the `<html lang>` attribute.
- **SEO**: review Open Graph and Twitter meta tags, and prefer **HTTPS** URLs.
- **Links**: remove deprecated references (e.g., Google+) and check for broken links.
- **Compatibility**: the site uses legacy jQuery; avoid unnecessary refactors.

## Where is the Thumbor server project?

If you are looking for the actual Thumbor image service, visit:  
- Source code: <https://github.com/thumbor/thumbor>  
- Documentation: <https://thumbor.readthedocs.io/>

## License

This website is open source. Unless otherwise noted in specific files, it follows this repository’s license.
