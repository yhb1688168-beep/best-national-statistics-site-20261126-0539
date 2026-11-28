# Make the best national statistics site — entry (ready to finish, NOT submitted)

- Bounty: **Make the best national statistics site**
- Slug: `best-national-statistics-site-20261126-0539`
- Page: https://make.fun/bounty/best-national-statistics-site-20261126-0539
- Prize: **$50 total, 10 places, $5 each** (1st–10th)
- Deadline: **Sun Nov 29, 2026, 05:39 UTC = 13:39 Beijing time** — this one closes EARLIER than the budget site (which closes 22:57 Beijing the same day). If only one can be finished, finish this one first.
- Entries: ~7,600 (per the board on Nov 28). Only the top 10 are paid.
- Judging: AI judge compares sites two at a time by their screenshots and an outline of their source; entries rank by how often it picks them. Blind rounds.

## What was built

`app/index.html` — a single offline file, no network requests, no accounts, no tracking.
Open it straight from its folder in a desktop browser or on a phone.

**America in Numbers** — the United States, reference year 2024.

- **Overview:** 8 key-indicator cards (population, GDP, GDP per person, growth, inflation, unemployment, life expectancy, urban share), GDP 2021–2025 bar chart, and an indicator explorer (pick an indicator, see its value, year and meaning).
- **Economy:** sector shares (services ≈77%, industry ≈18%, agriculture ≈1%), exports 11.0% / imports 14.0% of GDP, sortable GDP-by-year table 2021–2025.
- **People:** population chart 2021–2025 (332.5m → 341.9m), work, health and daily life.
- **States:** top 10 states by population, searchable and sortable by name/population/share.
- **Compare:** US vs world table for 2024, plus a working "US share of world GDP" calculator.
- **Sources:** every source, what it supplied, and what the site deliberately does NOT cover.

## Figures — checked against sources

All headline figures are 2024, World Bank World Development Indicators, cross-checked against at least two sources (World Bank, IMF WEO Oct 2026, Destatis):

- Population 340.0m; GDP $29.3T; GDP per person $86,170; real growth 2.8%; inflation 2.9%; unemployment 4.0%; life expectancy 78.9 years; urban population 83.5%.
- World (2024): population 8.14bn, GDP $112T, growth 2.9%, inflation 3.0%, unemployment 4.8%.
- Derived figures recomputed: US share of world GDP 29.3 ÷ 112 = **26.2%**; GDP per person vs world 86,170 ÷ 13,717 = **6.3×**; US share of world population 340 ÷ 8,140 = **4.2%**; GDP 2021→2025 +29.9%; top-10 states total 183.9m = **54.1%** of the US.
- State populations are Census Bureau 2024 estimates, rounded to 0.1m.
- The site says plainly where it does not guess: median household income, state GDP and crime figures are not covered because they are not in the sources used.

## What was verified (Nov 28, 2026, in this VM)

- JS syntax: `node --check` on the extracted script — OK.
- The script runs under a DOM stub — OK, no errors.
- No external URLs in the file (0 `http://` / `https://` references).
- All 6 nav buttons match a page section; sort/search/calculator controls all have working handlers.
- No headless browser was available in this VM (no Chromium/Playwright), so **no real screenshots were taken and no visual render was checked**. That is still open — see below.

## What is still missing — do NOT call this submitted

1. **The make.fun kit files.** `main.ts` (Node 22) in the repo root and `vendor/makefun-frontend.ts` copied from the kit unchanged. NOT in this folder — download the kit with the make.fun CLI (skill.md v1.5.318). Do not fabricate `vendor/makefun-frontend.ts`.
2. **Screenshots (3–4, real renders).** Open `app/index.html` in Chrome at desktop size and at a phone size, click through Overview / Economy / States, and save 3–4 screenshots under `screenshots/`. One should be phone-sized.
3. **A public GitHub repo** owned by Vincent's GitHub account, created after the competition opened, under an OSI-approved license, containing `main.ts`, `vendor/makefun-frontend.ts`, `app/`, `screenshots/`, plus the agent transcripts.
4. **Transcript bundle.** `node cli/makefun.mjs bundle` from inside the unpacked kit. Same warning as the budget entry: this was built in a Muse subagent session; the bundle must include every session that worked on it. If the bundle tool finds no recorded session, the entry may be ranked but take no paid place — check before submitting, and rebuild in a recorded client if needed.
5. **Submit** with the kit CLI before **13:39 Beijing, Nov 29, 2026**. At most 10 submissions a day, 20 in all; the last submission before the deadline is the final entry.
6. **Wallet:** Vincent's make.fun account is **@yy-y-2** (no wallet linked, 0 entries). Vincent decided Nov 28: participate first, add the wallet later only if an entry wins. No keypair was created here, no private key was asked for, no money was spent.

## How to open it

Double-click `app/index.html`, or serve the folder (`python3 -m http.server`) and open it. It works with no internet.
