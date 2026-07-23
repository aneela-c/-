# Aneela Chaudhry Portfolio

A responsive, one-page personal CV and portfolio website for Aneela Chaudhry. It uses semantic HTML5, Bootstrap 5, custom CSS, and vanilla JavaScript only.

## Run locally

Open `index.html` in a browser, or serve the project with any static web server. No build step or package installation is required.

## Structure

```text
index.html              Main page, SEO metadata, structured data, and CV content
css/style.css           Responsive visual design and animations
js/script.js            Reveal effects, sticky navigation state, and mobile menu behavior
assets/                 Portrait, résumé PDF, and favicon
```

## Content notes

The page is populated from the supplied résumé. The WhatsApp number is deliberately shown as `[Add WhatsApp number]`, because no number was included in the source material. Replace that placeholder and update the WhatsApp links in `index.html` with a `https://wa.me/<number>` URL when the number is available.

The supplied résumé is available from the site’s navigation as `assets/aneela-chaudhry-resume.pdf`.

## Accessibility and discovery

- Semantic landmark elements, a skip link, descriptive image alt text, accessible navigation labels, and responsive focus states are included.
- The page has descriptive metadata, Open Graph tags, and `Person` JSON-LD structured data to support SEO, answer engines, and other search/discovery systems.
- Motion is limited to small reveal and hover effects; the page remains fully usable without JavaScript.
