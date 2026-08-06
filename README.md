# Jumbo King Burger

Single-page site built on the real brand. No build step, no dependencies — open
`index.html` or serve the folder with any static host.

## Brand

Palette sampled directly from the logo artwork, not chosen by eye:

| Token | Value | Role |
|---|---|---|
| `--orange` | `#F27403` | Buttons, fills, accents on dark grounds |
| `--orange-ink` | `#B35400` | Small text on light grounds (full orange fails contrast on cream) |
| `--red` | `#DF1316` | Banner, item numbers, deal band |
| `--ink` | `#191D20` | Body text, borders, dark ground |
| `--cream` | `#FFF3E4` | Page ground |
| `--brown` | `#3C2517` | Behind food images while they load |

Three grounds only — cream, ink, red. One border width, one radius, one shadow.
Display type is Arial Black with a system fallback chain; no webfonts are loaded.

## Menu

Items, descriptions and prices are transcribed from the in-store printed menu
(`pic/menu-photo-1.jpg` in the working folder). Nine signature burgers and
sandwiches, sides, daily deals, kids meals, breakfast, desserts and beverages.

Each item's description is the prompt used to generate its photograph, which
doubles as the ingredient list.

## Images

`assets/img/` — food photography plus the logo.

The food shots were supplied as phone screenshots. They were cropped
programmatically: photo region detected by colour, then the status bar, prompt
bubble, keyboard and the Edit/download/share overlay pills removed. The
mozzarella board was cropped to drop a third-party brand mark. The logo
background was flood-filled from the corners to transparency so interior whites
survive.

Source resolution is modest (roughly 400px for the cropped shots, 1100px for the
hero). Good for cards, adequate for the hero. If higher-resolution originals
turn up, drop them in at the same filenames.

## Still to fill in

Addresses, opening hours, phone numbers, and the social and legal links are
placeholders. Everything else — items, prices, descriptions, taglines — comes
from the client's own menu.
