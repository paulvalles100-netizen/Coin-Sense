# Redesign "Coin Sense" (v2): a simple, modern, good-looking coin catalog with live spot prices

You are improving an existing single-file web app. `index.html` in this folder is v1 (it works and passed 30 browser tests). `prompt2.md` is the original build spec, and **every guardrail in it still applies**. Read both. Also read `verified-links.json` (trusted outbound links per coin, already checked by me).

## The new idea
The main point of the app is now a **Coin Catalog**: a beautiful grid of coin cards that shows what each coin's metal is worth right now and a rough price estimate, then sends the user to a trusted website to check the real price. The app is **not a store**. It never sells anything and never shows a real dealer price.

## Design direction (important: simple and stylish, not a cluttered store)
Do NOT copy JM Bullion or any store. Aim for a sleek, modern app with personality:
- **Simple, lots of breathing room.** Few elements per card. Big type for the numbers. Generous padding and spacing.
- **Soft dark theme by default** (deep warm charcoal / midnight with a hint of navy-brown), with **gold and silver glow gradients** (soft radial glows behind the hero and behind the coin art, subtle gradient borders on cards). Include a **light/warm mode toggle** (keep the existing theme toggle, restyle it). Keep WCAG AA contrast for text in both modes.
- **Rounded, friendly look**: large corner radii (18–24px), soft shadows/glows, pill-shaped buttons and filter tabs.
- **Friendly modern type** using only system fonts (e.g. `ui-rounded, "SF Pro Rounded", "Segoe UI Variable", system-ui, sans-serif`); no web fonts, no external requests. Big, confident headings.
- **Subtle motion**: gentle hover lift and glow on cards, a small tap/press scale on buttons, a soft fade/slide-in when cards appear, a tiny pulse on the "live" dot. Respect `prefers-reduced-motion`.
- Mobile-first. One column on phones, 2 columns on tablets, 3 on desktop. Large touch targets.
- Inline SVG only. No external images or fonts.

## Layout
1. **Header**: sticky, translucent/blurred, "Coin Sense" logo (small inline SVG coin mark + wordmark), a few nav links (Catalog, Calculator, Price check, Bullion vs. Collectible, Quiz, Glossary) collapsing to a menu on phones, and the theme toggle.
2. **Live spot ticker** just under the header (a slim rounded bar or pill row, not a heavy banner): Gold, Silver, Platinum with price per troy oz, a small live/stale dot, the source name and an "as of" time, and the label "Spot price, not a dealer price". The API gives no change %, so don't show one.
3. **Hero** (short): one line like "What is a coin really worth?" plus one sentence, and two buttons (Browse coins, Take the quiz). Keep it small so the catalog is visible quickly.
4. **Coin Catalog (home view)**: filter tabs as pills: **All / Gold / Silver / US / World / Pre-1965**. Pre-1965 = the 90% silver US coins and the Morgan dollar. Platinum Eagle appears under All and US. Cards for **all coins in the existing PRESETS** (keep the preset data and specs exactly as they are in v1).
   Each card, kept minimal:
   - an **inline SVG coin illustration** (gold-toned or silver-toned, platinum a cooler grey-silver) with a simple original design: the coin edge, inner ring, and the denomination or a simple emblem (eagle/leaf/buffalo silhouettes are fine if simple and original; otherwise just a ring and the weight text like "1 oz"). No copyrighted images. A soft glow behind it.
   - the coin **name** (and a small country/year-range tag like "United States").
   - one quiet line: **weight · purity** (for example "33.931 g · 0.9167") and the **pure metal content** in troy oz.
   - the **melt value** as the big number ("Metal value", live from the spot price) with a tiny caption "metal only".
   - **"Estimated dealer price"** as a smaller range (melt × (1 + low) to melt × (1 + high)) labeled "estimate, illustrative", with a one-line "Dealers set their own prices. Check theirs below."
   - **"Check price at"** pill buttons for the coin's links from `verified-links.json` (open in a new tab, `target="_blank" rel="noopener noreferrer"`, with a small "↗" mark). Use exactly the URLs in the JSON, nothing invented.
   - a **"Value breakdown"** button that scrolls to the calculator, prefilled with that coin (preset selected, spot taken from the live/manual spot), and also prefills the price checker's coin.
   Keep the cards calm: no badges, no star ratings, no stock info, no "sale", no countdowns.
5. Below the catalog, keep **all existing sections**, restyled to match the new look: Melt value calculator, "Is this price fair?" checker, Bullion vs. Collectible Coins (expandable cards + mini-demo), Beginner quiz with tips, Glossary, and the footer disclaimer. Don't change their logic or the calculation math. The quiz-results tips can link to the catalog where useful.

## Estimate ranges (illustrative config)
Add one clearly named config object, `ESTIMATE_PREMIUM_RANGES`, near `PREMIUM_BANDS`, with a comment: "ILLUSTRATIVE ONLY, chosen by the app author, not market data". Suggested ranges (low/high premium over melt): 1 oz gold and platinum bullion coins 3%–8%; 1 oz silver bullion coins 10%–30% (silver premiums are higher in percent); 1/2 and 1/4 oz gold eagles 6%–15%; 1/10 oz gold eagle 15%–35%; 90% silver coins 5%–25%. **Morgan dollar: no numeric range.** Show "Collector coin: price depends on date, mint mark and grade" and link to PCGS/NGC. Each coin gets a `category` key into this config. Show estimate ranges with rounding that avoids false precision (nearest dollar for gold/platinum, nearest 10 cents for silver under $100, etc.). Never call a price good/bad/deal/cheap/overpriced.

## Live spot prices
- Source: **Gold API** (https://gold-api.com), free, no key, CORS enabled, commercial use allowed, limit 6 requests/second (we make 3 requests per minute). Endpoints (verified working today):
  - `https://api.gold-api.com/price/XAU` (gold), `/price/XAG` (silver), `/price/XPT` (platinum)
  - Response example: `{"currency":"USD","exchangeRate":1.0,"name":"Gold","price":3781.75,"symbol":"XAU","updatedAt":"2026-12-09T14:07:06Z", ...}`. Use `price` (USD per troy oz) and `updatedAt` (ISO UTC) for the "as of" time. Treat the API as untrusted input: validate that `price` is a finite number > 0 and `updatedAt` parses, and never inject response text into the DOM as HTML.
- Fetch the three prices on load and every 60 seconds (sequentially, not simultaneously, with an `AbortController` timeout around 8 s). Pause the timer while the tab is hidden and refresh when it becomes visible again.
- Show the **source name ("Gold API"), the "as of" time in the user's local time, and a live status dot**: green "Live" if the data is under 5 minutes old, amber "Delayed" for 5–15 minutes, and **"Stale (over 15 minutes old)"** in a muted red/grey style beyond 15 minutes.
- **Fallback**: if the fetch fails or returns bad data, show a calm message ("Couldn't load live prices. Using the spot price you entered.") and fall back to the **editable manual spot prices** (the existing example values, clearly labeled "Example only, enter today's spot price"). The catalog must still work with manual values. Add a small control to let users switch between "Live" and "My own price" for each metal, and keep the manual inputs in the calculator.
- Live prices feed the catalog cards, the calculator's spot field (when "Live" is selected; the user can still override), and the price checker.
- USD only for live data. If the user picks another display currency, note that live prices are in USD and the app does not convert them, so they should enter their own spot price in that currency (use manual mode).
- Cite the source in the footer: "Spot prices from Gold API (gold-api.com). Spot price, not a dealer price. Data may contain errors; verify before relying on it." Also add the spot data to NOTES.md.
- The app stays one self-contained HTML file. The spot fetch is the **only** network request. All other behavior is unchanged: nothing the user enters is sent anywhere.

## Guardrails (all still apply)
No buy/sell advice, no price predictions, no "good deal / bad deal" language, premiums and estimates labeled illustrative, a clear note that the dealer's real price is on their site, spot labeled "not a dealer price", disclaimer in the footer and on quiz results ("Educational information only, not financial, tax, or legal advice. Prices and premiums change constantly; verify with current sources and consider consulting a qualified professional."), privacy rules, "Clear my answers" if localStorage is used. Outbound links only from `verified-links.json`.

## Quality
Keep semantic HTML, keyboard navigation, visible focus states, `aria-live` for live prices and calculator results, labeled inputs, validation, and "—" instead of NaN. Keep the pure calculation functions separate from the DOM code. Keep every element id that already exists in v1 where practical (my browser tests use them) and give new elements sensible ids: `spot-ticker`, `catalog`, `catalog-filters`, `coin-card-<presetId>`, `live-status`.

## Deliverable
Edit `index.html` in place (v1 is backed up). Append a "v2 changes" section to `NOTES.md` (what changed, the live price source and its terms, where the illustrative estimate ranges are, anything to verify). Reply with a short summary. Test your pure functions with node if you can.
