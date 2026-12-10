# Dec 9 games and calculators

Owned by Daniel Vahab. One folder per site under `sites/<cloudflare-pages-project>/`. Free, no registration, no paid APIs.

Deploys: `markbabyname123/civic-sites` > `.github/workflows/daily-games-calculators-deploy.yml` (which holds the Cloudflare token) checks out this repo daily and on demand and deploys each folder to its own Cloudflare Pages project. This repo holds no secrets.

| Site | Type | Live |
|---|---|---|
| Daily Home Price Guessing Game | game | https://daily-home-price-game.pages.dev |
| Daily City Guessing Game | game | https://daily-city-guess-game.pages.dev |
| Landlord Idle Tycoon | game | https://landlord-idle-tycoon.pages.dev |
| Solitaire, Sudoku and Minesweeper | game | https://solitaire-sudoku-minesweeper.pages.dev |
| Daily Market Prediction Game | game | https://daily-market-prediction-game.pages.dev |
| Crypto Mining Idle Game | game | https://crypto-mining-idle-game.pages.dev |
| Merge Houses | game | https://merge-houses-game.pages.dev |
| Daily Trivia Challenge | game | https://daily-trivia-challenge.pages.dev |
| Mini Games Hub | game | https://mini-games-hub-84k.pages.dev |
| Hue Code | game | https://hue-code-game.pages.dev |
| Crypto Tax Calculator | calculator | https://crypto-tax-calculator-usa.pages.dev |
| EV vs Gas Savings Calculator | calculator | https://ev-gas-savings-calculator.pages.dev |
| Is Your Rent a Rip-Off? | calculator | https://rent-rip-off-calculator.pages.dev |
| Rent vs Buy Calculator by City | calculator | https://rent-vs-buy-by-city.pages.dev |
| Social Security Claiming Age Calculator | calculator | https://social-security-age-calculator.pages.dev |
| State Tax and Paycheck Calculator | calculator | https://paycheck-tax-calculator-by-state.pages.dev |
| What If You Bought a House Calculator | calculator | https://what-if-you-bought-a-house.pages.dev |

Data notes: the home-price game, city game, rent vs buy and what-if-house pages use Zillow Research data (free with attribution; keep the Zillow credit line, do not resell raw data; re-check Zillow terms before ads). The market prediction game's Bitcoin history comes via FRED from Coinbase; check that series' terms before monetizing at scale. Everything else is public-domain government data or no data. The rent rip-off calculator uses only HUD Fair Market Rents (FY2026) and U.S. Census Bureau ACS 5-year median gross rents (B25064, B25031; 2020-2024 and 2015-2019); Zillow data was removed Dec 9, 2026. The data pages are Dec 9, 2026 snapshots; ad placeholders and owner setup notes from the source files were hidden or removed.
