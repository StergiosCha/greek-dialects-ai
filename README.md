# Greek dialects and AI: team site (draft)

Bilingual (Greek/English) website of the ILSP/ATHENA RC and ARCHIMEDES team working on AI for Modern Greek dialects and non-Greek Balkan varieties.

Static site, no build step. Everything is in `index.html`. To change content, edit the data lists near the end of that file:

- `V`: varieties shown on the map and in the cards (name, colour, resources, "in progress" flag, link)
- `R`: resources (data, models and tools, specifications)
- `N`: news. Items older than 12 months move to the archive by themselves
- `HL`: which news items scroll in the strip under the tabs
- `P`: publications
- `T`: team (two prepared entries are commented out until the people agree)

Files:

- `dialect_model.json`: dialect identifier (10 varieties), trained on GRDD+ and a balanced Standard Greek set. Runs in the browser.
- `methodology_el.png`: the team's figure "Από τα ετερογενή δεδομένα στους γλωσσικούς πόρους"
- `logos/`: ILSP / ATHENA RC logo, Greek and English
- `team/`: team photos, 400x400

To preview locally: `python3 -m http.server` in this folder, then open http://localhost:8000
