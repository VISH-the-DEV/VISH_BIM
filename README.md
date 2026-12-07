# VISH_BIM portfolio (static site)

No build step. Deploy this folder as-is on Vercel (framework preset: **Other**, build command empty, output directory empty).

- `index.html` – the whole site (HTML, CSS, JS)
- `IMG/` – WebP images, favicons, and social preview image
- `VIDEO/mep-clash-explainer.mp4` – Navisworks clash explainer (plays on the page)
- `PDF/` – Local project PDFs linked from the project cards
- `vercel.json` – security headers and caching
- `404.html`, `robots.txt`

## Preview with VS Code

Open the `VISH_BIM` parent folder in VS Code, then click **Go Live** in the status bar.
The included workspace setting starts Live Server at `http://127.0.0.1:5500/` and serves
the `vish-bim-website` folder. Alternatively, use **Run and Debug** and select
**Launch VISH_BIM on Live Server** after starting Go Live.

Asset and PDF links are relative to `index.html`, so the project can be moved without changing its local file paths.
After you know your final domain, change `IMG/og-image.jpg` in the `og:image` meta tag to the full URL
(for example `https://your-domain.com/IMG/og-image.jpg`) so link previews work on WhatsApp and LinkedIn.
