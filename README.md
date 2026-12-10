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

Data notes: every housing figure on these sites is U.S. federal government data in the public domain. The home-price game and city game use U.S. Census Bureau American Community Survey 2020–2024 5-year median home value (B25077) and median gross rent (B25064); the city game also uses HUD FY2026 Fair Market Rents, Census population estimates and NOAA climate normals. Rent vs buy uses ACS 2024 1-year metro medians (B25077, B25064) plus the FHFA House Price Index (all-transactions, Q3 2026) for home-price change. What-if-you-bought-a-house uses each city's ACS 2024 median home value carried through time with its metro's FHFA House Price Index (2000 to Q3 2026). The trivia game's housing questions use ACS 2024 and HUD. The rent rip-off calculator uses HUD Fair Market Rents (FY2026) and ACS 5-year median gross rents (B25064, B25031; 2020-2024 and 2015-2019). Mortgage rates (Freddie Mac PMMS) and the market prediction game's Bitcoin history come via FRED; check those series' terms before monetizing at scale. The data pages are Dec 9, 2026 snapshots; ad placeholders and owner setup notes from the source files were hidden or removed.
