# Build: "Coin Sense": a beginner's guide to what a gold or silver coin is really worth

Build a **single-page interactive web app** as **one self-contained HTML file**, with all HTML, CSS and JavaScript inline. Don't use external libraries, CDNs, frameworks, build steps or API keys. It must work when opened straight from disk and on a phone.

## Who it's for and what it's for
The users are complete beginners thinking about buying their first gold or silver coins. They don't know terms like "spot price," "premium," "fineness," or "numismatic." The app helps them understand **what a coin is actually worth before they buy**, so they can judge a dealer's price instead of guessing.

The tone should be friendly, plain-language and calm. Don't hype anything or create urgency. Explain each term the first time it appears, using a tooltip or an expandable "What does this mean?" link.

## Ground rules (very important)
1. **No financial advice.** The app teaches. It must never tell users whether to buy, what to buy, how much to spend, what share of their money to put in metals, or what prices will do. Don't include price predictions or say things like "gold is a good investment right now."
2. **No made-up live data.** Don't hardcode a "current" spot price and present it as real. Spot prices are **user-editable inputs**. Prefill them with clearly labeled *example* values ("Example only, enter today's spot price") and show a note telling users to check a current source before relying on any number.
3. **Premiums are illustrative, not facts.** Don't present specific dealer premium percentages as current market facts. Wherever typical ranges appear, label them "illustrative," and say that premiums vary by dealer, product, quantity, payment method and market conditions.
4. **Coin specifications must be accurate.** Use official mint specifications for the coin presets. If you're unsure of a value, leave that coin out rather than guess. Add a code comment above the preset data saying the specs should be verified against official mint sources before publishing.
5. **Privacy.** Nothing the user enters is sent anywhere. All logic runs in the browser. Saving quiz answers in `localStorage` is fine but optional, and if you do it, include a "Clear my answers" button.
6. Show a short, visible disclaimer in the footer and on the quiz results screen: "Educational information only, not financial, tax, or legal advice. Prices and premiums change constantly; verify with current sources and consider consulting a qualified professional."

## App structure
A sticky top nav (it collapses to a menu on mobile) with these sections:

### 1. Start Here (intro)
- A 3–4 sentence explanation of the three layers of a coin's price:
  **Melt value** (the metal inside) → **Dealer premium** (what dealers add for minting, distribution, overhead and profit) → **Collector value** (extra value from rarity, condition and demand).
- A simple visual: a stacked horizontal bar labeled with those three layers.
- Buttons that jump to the calculator, the "Is this price fair?" checker and the quiz.

### 2. Melt Value Calculator
Inputs:
- **Metal**: gold or silver (with platinum as an optional extra).
- **Spot price per troy ounce**, editable, with an "example value" label and a "last updated by you" date field.
- **Coin preset dropdown** (it fills in the fields below), plus a "Custom coin" option.
- **Gross weight**, with a unit toggle for grams or troy ounces.
- **Purity / fineness**, entered as a decimal (0.999), a percentage (99.9%) or a karat (22k). Convert between them and show all three forms.
- **Quantity**.

Outputs, updating live as the user types:
- Pure metal content in troy ounces and in grams.
- Melt value per coin and in total.
- A "Show the math" toggle that walks through the formula step by step with the user's own numbers:
  `melt value = gross weight (troy oz) × purity × spot price`
- Use **1 troy ounce = 31.1034768 grams**. Add a short note explaining that a troy ounce is not the same as the ounce on a kitchen scale.

Teaching moment: explain that some coins (for example, 22-karat gold coins) weigh *more* than one ounce in total but contain exactly one troy ounce of pure gold, because the rest of the weight is alloy metal added for durability. The calculator should make this visible.

Coin presets: include common beginner coins such as the American Gold Eagle (1 oz), Canadian Gold Maple Leaf (1 oz), South African Krugerrand (1 oz), American Silver Eagle, Canadian Silver Maple Leaf, British Britannia (silver), pre-1965 US 90% silver dimes, quarters and half dollars, and the Morgan silver dollar. Store each as data with `name`, `metal`, `grossWeightGrams`, `purity`, `fineContentTroyOz` and `notes`. Include each one only if you're confident in its official specs.

### 3. "Is This Price Fair?" Checker
- The user enters a dealer's **asking price** for a coin (or picks a preset and enters the price), along with the spot price.
- The app shows:
  - Melt value
  - **Premium over melt** in dollars and as a percentage
  - Plain-language context, e.g. "You'd be paying $X above the metal value. Bullion coins usually carry some premium; compare this with several reputable dealers."
- An optional **dealer buyback price** input. If the user enters it, show the **spread** (asking price minus buyback price) and explain: "If you bought and immediately sold back, this is roughly what you'd lose. Prices would need to rise by about this much just for you to break even."
- Don't call any price a "good deal" or a "bad deal." Use neutral bands with careful wording, for example "close to melt," "moderate premium," and "high premium: find out why (collectible? proof? small size?)". Note that the thresholds are illustrative and you chose them, not an industry standard. Keep the thresholds in one clearly named config object so they're easy to change.
- Explain why premiums differ:
  - Smaller coins (1/10 oz) usually carry a higher *percentage* premium than 1 oz coins.
  - Proof and special-finish coins cost more to make.
  - Premiums can widen when demand is high.
  - The payment method (card vs. bank transfer) can change the price.
  - Government-minted coins vs. privately minted rounds.

### 4. Bullion vs. Collectible Coins
An explainer section with expandable cards covering:
- **Bullion coins**: valued mainly for their metal content.
- **Numismatic (collectible) coins**: may be worth far more than melt value because of:
  - Rarity and mintage (how many were made, and how many survive)
  - Condition and grade, with a brief explanation of the 1–70 grading scale
  - Third-party grading and certification
  - Key dates, mint marks and errors
  - Historical significance and collector demand
  - Eye appeal
- **Beginner cautions**, written neutrally:
  - Collectible value is subjective and harder to resell at a "fair" price than bullion.
  - Be cautious of heavily advertised "limited edition" or "commemorative" products priced far above melt value. Ask what you could sell them back for.
  - Never clean a coin. It can destroy collector value.
  - Counterfeits exist. Buy from established, reputable sellers and learn basic checks (weight, dimensions, magnet test, with its limits explained).
- An interactive mini-demo: a slider for "condition" and a toggle for "rare date." Show how a hypothetical coin's value could move far away from its melt value. Label it clearly: "Hypothetical illustration, not real prices."

### 5. Beginner Quiz → Personalized Tips
A short quiz of 6–8 questions, one per screen, with a progress bar and back/next buttons. Ask about:
1. **Knowledge level**: Never bought any / have read a little / have bought a few coins
2. **Main goal**: Learning and curiosity / long-term holding of physical metal / collecting for the hobby / a gift / not sure yet
3. **Starting budget range**: e.g. under $100 / $100–500 / $500–2,000 / over $2,000 / prefer not to say. Use the budget **only** to decide which explanations are most relevant (e.g. why fractional coins cost more per ounce). Never use it to say how much to spend.
4. **Metal interest**: Gold / silver / both / unsure
5. **Storage**: Do they have a safe place to store coins?
6. **Selling plans**: Have they thought about how they'd sell later?
7. Optional knowledge check: one or two simple questions, e.g. "What is melt value?", with feedback on each answer.

Results screen:
- 5–8 tips chosen by simple, transparent rules (a readable mapping of answers to tips in the code), grouped under headings like "Before you buy," "When comparing prices," "After you buy."
- Example tip topics: understand spot vs. premium; compare several dealers; ask about buyback prices; how fractional and full-ounce premiums compare; storage and insurance considerations; keep receipts and records; taxes on precious metals vary by country and state, so check with a tax professional; spotting counterfeits; collectibles need much more expertise.
- Each tip links to the relevant section of the app.
- No product recommendations, no allocation percentages, no "you should buy X."
- Show the disclaimer prominently.
- Buttons: "Retake quiz," "Print / save my tips" (print-friendly CSS).

### 6. Glossary
A searchable glossary of about 20 terms: spot price, melt value, premium, spread, bid/ask, buyback price, troy ounce, fineness, karat, alloy, bullion, numismatic, proof, BU (brilliant uncirculated), mintage, mint mark, grade, slabbed coin, round vs. coin, junk silver, etc.

## Design
- Clean and modern. Use a warm neutral background with gold and silver accent colors, and keep text contrast WCAG AA compliant.
- Mobile-first, responsive layout. Calculator inputs should be large and touch-friendly.
- Use CSS variables for the theme. A dark-mode toggle is optional.
- Make the numbers easy to scan: large melt value figure, clear labels, consistent currency formatting via `Intl.NumberFormat`. Include a currency selector (USD default), and note that spot prices must be entered in the chosen currency.
- Simple inline SVG icons and illustrations only; no external images.

## Accessibility and quality
- Semantic HTML, labeled inputs, keyboard navigable, visible focus states, `aria-live` on calculator results.
- Validate inputs: no negative numbers, purity between 0 and 1 (or 0–100%), helpful inline error messages.
- Handle empty or partial input gracefully (show "—" rather than NaN).
- Keep calculation logic in small pure functions (`toTroyOz`, `meltValue`, `premiumPct`, `spread`), separate from the code that updates the page.

## Deliverable
1. The complete single HTML file.
2. After the code, a short list of:
   - Any coin specifications or facts you were unsure about and that I should verify.
   - Every place where example or illustrative numbers are used, so I can review them.
   - Ideas for future versions (e.g. optional live spot-price feed, which would need a data provider and its terms of use checked).

Before finishing, test the calculator by hand with at least two presets and one custom coin, and confirm that the "Show the math" numbers match the displayed result.
