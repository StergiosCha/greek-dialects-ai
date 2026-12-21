# Greek dialects and AI: team site (prototype)

Bilingual (Greek/English) website of the ILSP/ATHENA RC and ARCHIMEDES team working on AI for Modern Greek dialects and non-Greek Balkan varieties.

Static site, no build step. Everything is in `index.html`.

- `dialect_model.json`: character n-gram dialect identifier (10 varieties), trained on GRDD+ and the UD GDT/GUD treebanks. Runs in the browser.
- Live apps (Svarna, Dialect Generator, Linguistic distance, Greek NLP Swiss Knife) are served from Azure Container Apps and linked or embedded.

To preview locally: `python3 -m http.server` in this folder, then open http://localhost:8000
