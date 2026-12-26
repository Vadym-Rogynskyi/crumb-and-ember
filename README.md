# Crumb & Ember

A wood-fired bakery that tells you what is coming out of the oven right now, and holds your loaf until you get there.

**Live site:** https://vadym-rogynskyi.github.io/crumb-and-ember/

![Screenshot of Crumb & Ember](cover.jpg)

> This is a design concept. The company, its products and its prices are fictional, and nothing here takes payment.

## What it does

- Live oven board driven by the real time of day
- Illustrated breads drawn in code
- Box builder with pickup times that respect the bake
- Freshness clock for every loaf
- Remembers your order

## How it is built

Plain HTML, CSS and JavaScript with no framework, no build step and no tracking. Fonts are open source and hosted in this repository. To run it locally, serve the folder (for example `python3 -m http.server`) and open `index.html`.

| File | Purpose |
| --- | --- |
| `index.html` | Page structure and text |
| `style.css` | Layout, type and color |
| `app.js` | All the behaviour specific to this site |
| `kit.js` | Small helper functions |

Built by Vadym Rogynskyi with Claude.
