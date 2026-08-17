# Legends of the Bozo — card browser

A browsable gallery of the full custom card set: 286 card faces you can filter by
type, aspect, rarity, trait and card number, or search by name and rules text.

**[Browse the set →](https://firetiger777.github.io/legends-of-the-bozo/)**

## What's here

| Path | |
|---|---|
| `index.html` | The page |
| `style.css` | Styles |
| `app.js` | Filtering, sorting, and the card view |
| `cards.js` | Card data — generated, one entry per face |
| `thumbs/` | 400px grid images |
| `full/` | Full-size card images |

This repo holds only the published site. It is generated output — the card
sources, artwork and render pipeline live elsewhere.

## Running it locally

No build step and no dependencies. Open `index.html` in a browser, or serve the
folder with anything static:

```
python -m http.server
```

## Regenerating

The site is rebuilt from the card pipeline with:

```
node scripts/09-build-site.js        # writes cards.js
powershell -File scripts/make-site-images.ps1   # writes thumbs/ and full/
```

Copy the resulting `site/` folder over this repo's contents and push.
