# Weed or not?

A playable story about weeds and the worlds they hold up.

Spot the creatures living in a roadside patch, move purslane from a cricket ground to a kitchen to a meadow, then grow a pioneer vine on a storm-hit beach and set invasive lantana loose in a forest to see what each one does to the land.

Story and illustrations by [Wonder Yonder](https://wonder-yonder.com).

## Run it

It's a static site with no build step. Open `index.html` through any web server, for example:

```
python3 -m http.server
```

Then visit http://localhost:8000. Opening the file directly (file://) mostly works, but the cover's swaying-plant animation needs a server.

To publish on GitHub Pages: push this folder to a repository, then go to Settings → Pages and serve from the main branch root.

## Files

| File | What it is |
|---|---|
| `index.html` | The whole explainer: layout, styles and game logic |
| `img/cover.webp`, `img/cover-mask.png` | Cover art, and the mask that limits the sway animation to the plant |
| `img/eco-full.webp`, `img/eco-loop.mp4` | Ecosystem scene (still and animated loop) |
| `img/pur-pitch.webp`, `img/pur-kitchen.webp`, `img/pur-meadow.webp` | Purslane in three places |
| `img/spread.webp` | Pioneers vs invasives background |
| `img/beach.webp`, `img/lantana.webp` | Game backgrounds |
| `img/walk.webp`, `img/tx-lilac.webp` | Ending scene and texture |
| `img/thumb.jpg` | Social share image (1200×630) |

## Notes

- **Fonts:** Boldonse and Antic load from Google Fonts.
- **Share image:** social sites need a full web address for `og:image`. Once the site is live, change `content="img/thumb.jpg"` in `index.html` to the full URL, such as `https://your-site.com/img/thumb.jpg`.
- **Sign-ups:** "Notify me" submits to a Google Form. The form address and email field ID are near the end of `index.html` (`FORM_URL` and `EMAIL_ENTRY`).
- **Layout:** phones use the full screen. Tablets and computers show the same mobile layout as a phone-sized frame.
