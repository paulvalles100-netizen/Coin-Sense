# Coin Sense

Coin Sense is a single-page educational web app for beginners who are thinking about buying gold or silver coins. It explains what a coin is worth before you buy: the metal inside (melt value), an illustrative range of what dealers might charge, and why some coins are worth more to collectors. It does not sell coins.

**Live demo:** [paulvalles100-netizen.github.io/Coin-Sense](https://paulvalles100-netizen.github.io/Coin-Sense/)

This is Paul Valles’s portfolio project for Miami Dade College GEB1432, Applied AI.

## Features

- Live gold, silver, and platinum spot prices from [Gold API](https://gold-api.com), with a manual price you can type in if the feed is unavailable
- A coin catalog that shows each coin’s metal value and an illustrative dealer estimate
- Links out to trusted dealers and mints so you can check the real asking price
- A melt value calculator (weight, purity, and quantity, with the math shown)
- An “Is This Price Fair?” checker for premium over melt and the buy/sell spread
- A beginner quiz that asks about knowledge, goals, and budget, then offers tips
- A plain-language glossary

Estimates are labeled illustrative. Premiums vary by dealer, product, quantity, payment method, and market conditions.

## How it was built

The app is one self-contained `index.html` file. Three prompts in `prompts/` produced it:

1. **Prompt 1** (`prompts/prompt1.txt`) asked an AI to write a detailed build prompt for a beginner’s coin app.
2. **Prompt 2** (`prompts/prompt2.md`) is that generated prompt. Claude Code, on Claude Opus, used it to build the first version.
3. **Prompt 3** (`prompts/prompt3-redesign.md`) redesigned the app into the current catalog, with live spot prices and the same teaching guardrails.

## Disclaimer

Educational information only, not financial, tax, or legal advice. Prices and premiums change constantly. Verify figures with current sources, and consider consulting a qualified professional before you buy or sell.
