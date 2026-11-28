**Live URL:** <https://nike-pegasus-shoe-launch.vercel.app>

# Nike Pegasus 43 – mobile product page prototype (375px)

A single-file, no-build prototype of a mobile product page for the Nike Pegasus 43. It is designed for a 375px-wide screen and stretches to fill any phone up to 480px wide (for example a Galaxy A17 at 412px). The two goals are **zero layout shift while loading** and **key information and actions within thumb reach**.

The live site is on Vercel and redeploys on every push to `main`. A mirror is on GitHub Pages at <https://noodiefroggo.github.io/pegasus-43-mobile-pdp/>. Open it on a phone, or in DevTools at 375px wide.

> This is a concept prototype, not affiliated with or endorsed by Nike. The three product photos are AI-generated images of an unbranded shoe, and the reviews are placeholders. The product copy is draft copy written for the prototype, not official Nike text or specs.

| First screen (before launch) | Size sheet (after launch) | Size guide | Loading |
|---|---|---|---|
| ![First screen](screenshots/01-first-screen.jpg) | ![Size sheet](screenshots/02-size-sheet.jpg) | ![Size guide](screenshots/03-size-guide.jpg) | ![Loading skeleton](screenshots/04-loading.jpg) |

## Lighthouse

**100 performance · 100 accessibility · 100 best practices · 100 SEO**, on the live URL with mobile settings for a slow phone.

![Lighthouse scores: 100 for performance, accessibility, best practices and SEO](lighthouse/scores.png)

| Metric | Result |
|---|---|
| First Contentful Paint | 0.9 s |
| Largest Contentful Paint | 1.1 s |
| Total Blocking Time | 10 ms |
| Cumulative Layout Shift | 0 |
| Speed Index | 1.3 s |
| Time to Interactive | 1.1 s |
| Total page weight | 149 KiB |

- **Full report:** [open the HTML report](https://nike-pegasus-shoe-launch.vercel.app/lighthouse/mobile-slow4g.report.html) (served from the live site), or see [`lighthouse/`](lighthouse/) for the HTML and JSON files.
- **Settings** ([`lighthouse/config.json`](lighthouse/config.json)): Lighthouse 13.6.0, mobile, 375 × 812 at 3x, simulated Slow 4G (150 ms RTT, 1.6 Mbps) and a 4x CPU slowdown. These match the slow-phone profile the speed budget uses.
- **Run:** 28 Nov 2026, 18:35 UTC, against commit `4d839d8`. The first run scored 96 for best practices and 91 for SEO, because of a missing favicon (a 404 in the console) and no meta description. Both were fixed before this run.
- **To repeat it:** `npx lighthouse@13.6.0 https://nike-pegasus-shoe-launch.vercel.app/ --config-path=lighthouse/config.json --output=html --output=json --output-path=lighthouse/mobile-slow4g`

## Run it

The page loads stock from `pegasus-43-stock.json`, so serve the folder rather than opening the file directly:

```bash
python -m http.server 5175
```

Then open <http://localhost:5175/> with a 375px-wide viewport (in DevTools, choose a device such as iPhone 12/13 mini or iPhone SE).

## Files

| File | What it is |
|---|---|
| `index.html` | The whole prototype: HTML, CSS and JS, with no dependencies |
| `pegasus-43-stock.json` | Stock data: 26 sizes with price, colorway, stock level and launch date (snapshot of 8 Dec 2026: 7 low stock, 9 sold out) |
| `images/` | Hero photos (side, top, outsole), AI-generated in Figma, as 750px and 1200px WebP (17–53 KB each) |
| `speed-budget.json` | Speed budget for a slow phone: Lighthouse performance ≥ 90, size grid moves 0 px, size buttons ≥ 44 px |
| [`BUILD_PROMPT.md`](BUILD_PROMPT.md) | The prompt that describes how to build this prototype |
| `screenshots/` | Images used in this README |
| `lighthouse/` | Lighthouse report (HTML and JSON), its config and the score image |

## Page structure (375 × 812)

| # | Part | Height |
|---|---|---:|
| – | Status bar safe area | 47 |
| 0 | Back and cart buttons (laid over the image) | 0 |
| 1 | Hero image, `40svh` | 325 |
| 2 | Name, colorway, price | 108 |
| 3 | Size selector: 60 header + 464 grid | 524 |
| 4 | Details: description and 3 expandable rows | 324 |
| 5 | Reviews ("open at launch" state) | 116 |
| 6 | Sticky cart bar + bottom safe area | 114 |

On a 375 × 667 screen the hero is 267px and the cart bar is 80px.

## Design decisions

- **Layout is fixed before first paint.** Every loading skeleton uses the same box as the content that replaces it. Name, price and the cart bar are in the HTML, the page uses system fonts so no web font swaps in, and nothing is inserted above existing content. The built-in meter reports a CLS of **0**.
- **Checked on a slow phone.** On 28 Nov 2026 the page was tested at 375 × 812, 3x, Slow 4G and a 4x CPU slowdown, both locally and live. The size grid's top edge stayed at 492.8px from first paint to fully loaded, including slow and failed stock loads. CLS was 0 and Lighthouse performance was 100. `BUILD_PROMPT.md` describes how to repeat the check.
- **Fills phones from 360 to 480px wide.** The page, cart bar and sheets share one `--app-max: 480px` cap, so every phone width is filled edge to edge and tablets and desktops get a centred 480px column. Only widths change: the size buttons go from 73px at 360 to 86px at 412 and 90.5px at 430, and heights stay fixed, so a wider screen never moves anything down. It was checked at 360, 375, 412, 430 and 768px with no sideways scroll and a CLS of 0.
- **The hero uses `svh`, not `vh` or `dvh`**, so it doesn't resize when the mobile browser toolbar collapses. It is 40% of the screen height.
- **Price is shown once, under the name** (option B): a large `$140` with tax and shipping text beside it. The alternative, price to the right of the name (option A), is kept behind `?price=a` for comparison. Option B costs 36px, so on a 667-tall screen two full rows of sizes show above the cart bar, with the third peeking out.
- **The colorway is a label under the name.** Price and colorway are the same for every size, so the size buttons carry only the size and its stock status.
- **Size grid:** 4 columns × 7 rows of 76.75 × 56 buttons with 12px gaps, in `display_order` from the stock file. Each button reads "M 9.5" over "W 11", because both on one line won't fit at this width.
  - **Available:** white with a 1.5px stroke.
  - **Low stock (1–5 left):** an 8px amber dot, and the cart bar says "Only N left".
  - **Sold out:** grey with a diagonal line and disabled. Sold out is shown by shape as well as colour.
  - **Selected:** solid black.
- **Mis-tap protection:** the gaps between buttons are dead space, and a selection only happens when the finger is released, so scrolling never selects a size. Tapping a size never adds to the cart.
- **Accessibility:** the sizes are a native radio group, and each one reads in full, for example "Men's 13.5, women's 15, 2 left". Sheets are modal: the page behind them is inert, Escape closes them and focus returns to where it was. Shimmer and transitions turn off when reduced motion is on.
- **Sticky cart bar:** one 343 × 56 button whose label follows the state:

  | State | Button text |
  |---|---|
  | Loading | "Loading sizes" (disabled) |
  | Load failed | "Try again" (retries) |
  | No size chosen | "Select size · $140" (opens the size sheet) |
  | Size chosen | "Add to Cart · $140" with "M 13.5 / W 15 · Only 2 left" under it |
  | Adding | Spinner |
  | Added | "Added · View cart" |
  | Before launch | "Notify me · Launches 10 Dec" (asks for a size first) |
- **Size sheet:** the same grid, reachable with the thumb from anywhere on the page. It stays in sync with the page grid and closes with the X, by tapping the backdrop, with Escape or by swiping down.
- **Before the launch date** (`launch_date` in the stock file) the page assumes no early ordering, so the main action is a launch alert instead of add to cart.
- **No invented reviews or numbers.** Reviews show "Reviews open at launch". The hero photos are AI-generated stand-ins with no logos or text. The Details copy is a draft with no weights, drops or other specs, so it can be swapped for approved copy without changing the layout: the description fits in its fixed three lines.

## Prototype controls

The page has a hidden panel for switching states. Add `?controls=1` to the URL to show it at the bottom of the page. Each setting is also a URL parameter:

| Param | Values |
|---|---|
| `launch` | `auto` (compares today with the launch date), `pre`, `live` |
| `price` | `b` (default, under the name), `a` (right of the name) |
| `stock` | `normal`, `slow` (2.5s skeleton), `fail` (first load fails, then retry) |
| `add` | `ok`, `fail` (first add or alert fails) |
| `reviews` | `launch`, `skeleton` |
| `frame` | `812` (47 / 34 safe areas), `667` (20 / 0), or the device's own |
| `controls` | `1` shows the panel (hidden by default), `open` shows it expanded |

## Still open

- Real product photos to replace the AI-generated ones, and real reviews. Approved copy and specs to replace the draft Details text.
- Whether early ordering is allowed before launch.
- Currency: the stock file has no currency, and USD is assumed.
- The cart bar label moves 8px when "Sizes didn't load" appears under it. It's below the size grid, so the budget doesn't count it.
