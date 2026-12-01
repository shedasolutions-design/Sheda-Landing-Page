# Sheda Solutions website

The website at [sheda.app](https://sheda.app), and the source of the [Sheda Solutions documentation](https://sheda-solutions.gitbook.io/sheda-solutions).

**Revolutionizing real estate operations.** Sheda Solutions is a decentralised market where people rent, buy, sell, build and invest in property directly with each other. Your money waits in escrow until the deal is done, and every record is on the blockchain.

**App:** https://market.sheda.app · **Testing:** https://testing.sheda.app · **Website:** https://sheda.app · **Documentation:** https://sheda-solutions.gitbook.io/sheda-solutions

## What's here

| Path | What it is |
| --- | --- |
| `index.html`, `about.html`, `contact.html` | The site's pages |
| `css/site.css` | The one stylesheet every page uses (header, footer, sections, buttons) |
| `js/site.js` | The one script every page uses (menu, tabs, scroll effects, contact form). Add `?static` to a URL to turn off the fade-in, for screenshots. |
| `images/`, `font/` | Images, and the Inter and Manrope fonts |
| `gitbook/` | The documentation. GitBook syncs it from this repository (see `.gitbook.yaml`); edit the Markdown here and push. |

`gitbook/` and `.gitbook.yaml` are not deployed to the website (see `.vercelignore`).

## Running it

Static HTML, CSS and JavaScript, with no build step. Open `index.html` in a browser, or serve the folder:

```bash
npx serve .
```

## Deploying

Pushing to `master` deploys the website to sheda.app. The documentation updates from its synced branch within about a minute of a push.

## Brand rules

- **Sheda Solutions** in full; **Sheda Collections** for owning shares in homes.
- "Revolutionizing real estate operations" and "Affable. Available. Affordable. Secure." word for word.
- Sheda Solutions is a decentralised market: people deal directly; it never "lists", "sells" or "finances" property itself.
- Deals go Buy now / Rent now / Make an offer → escrow → **Book appointment**. Never "book a viewing".
- Colours: red `#c1272d`, ink `#121216`. Fonts: Manrope for headings, Inter for body text.

## Licence

MIT.
