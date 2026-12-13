# Macroglobe

**The world economy on a globe you can spin.**

Spin the Earth, click a country, and a panel explains its economy in plain English or Spanish: growth, inflation, jobs, taxes, debt, trade, what it produces and the latest economic news. Every number shows where it came from and what year it's for.

**Try it: [macroglobe.vercel.app](https://macroglobe.vercel.app)** · free, no account needed to explore

![Macroglobe start page](docs/start-page.jpg)

> This repo is the public page for the project. The source code is private for now.

## Version 1.0 (December 2026)

- **3D globe** with 10 map layers (GDP, growth, inflation, unemployment, debt and more), a time slider from 1990 to the IMF's forecasts, trade routes drawn as arcs and live news dots
- **Country panels** for 218 countries with 8 tabs: snapshot, a plain-language explanation, production, trade, taxes, money and markets, people, news. An "Explain like I'm 15" switch rewrites every description in simpler words
- **Taxes in detail:** corporate, top income, VAT and tariff rates, where each government's tax money comes from, and how that changed since 1990
- **Rankings** for 37 indicators with filters and Excel download
- **Compare** 2 to 6 countries side by side
- **Economic news from 60+ languages**, refreshed every 15 minutes and translated into English and Spanish
- **Countries** and **Topics** sections that read like articles, for people who'd rather not use the globe
- English and Spanish, light and dark mode, works on phones
- Optional Google sign-in to keep a watchlist and download data

![Japan's country panel on the globe](docs/globe-country-panel.jpg)

![Rankings page](docs/rankings.jpg)

## Data

All free and public: IMF World Economic Outlook, World Bank, OECD Global Revenue Statistics, Tax Foundation, Harvard's Atlas of Economic Complexity, GDELT news and Natural Earth borders. Data refreshes on its own: news every 15 minutes, indicators weekly or monthly.

## Built with

Next.js, TypeScript, Tailwind CSS, MapLibre GL, Apache ECharts, Supabase (Postgres with row-level security and Google sign-in) and Vercel. 90 unit tests and 93 browser tests run before every release.

## Problems I ran into (and how I solved them)

**The 3D library crashed on the globe.** I started with deck.gl for the trade arcs, but its overlay broke on MapLibre's globe view. I dropped it and drew the arcs and news pulses as native map layers, which also made the page lighter.

**The country borders were too heavy.** A detailed world map is a lot to send to a phone. I wrote a script that simplifies the shapes, which brought the file down to about 200 KB compressed.

**No free worldwide dataset for VAT exists.** The OECD covers its 38 members, and that's it. For the rest I read Wikipedia's tables carefully, mark those numbers as coming from Wikipedia, and show "Not available" when a country has a range instead of one rate.

**APIs that push back.** The OECD's API rate-limits bursts and answers with errors if you ask for the wrong format. The IMF refuses requests from cloud servers. The hardest one was news: GDELT's search API is so overloaded it refused almost every request, and countries ended up with empty news tabs. I stopped using the search API and switched to GDELT's raw files, which it publishes every 15 minutes: one of English articles and one translated from 65 languages. The job downloads both, keeps the stories tagged with several economy themes, files each one under the news site's country (or the country it talks about most) and caps how many any one country gets. It went from a couple of stories an hour to about a hundred every 15 minutes.

**Showing outside images safely.** The site has a strict security policy that blocks images from other websites. Instead of loosening it, every news and country photo goes through the site's own image route, which checks the address, the file type and the size first.

**Sign-in sent people to the wrong page.** After Google sign-in, everyone landed on the home page instead of where they started. The fix was to remember the starting page in a secure cookie before leaving for Google.

**Security from day one.** Every database table has row-level security, and there are tests that act as a stranger and as two different users to make sure nobody can read someone else's watchlist. Secrets never reach the browser.

## Want to help?

I'm looking for people who'd like to work on Macroglobe with me, especially on:

- **Monetization:** how a free, education-first site like this can pay for itself without ruining it (premium data exports, a version for schools, sponsorships, an API?)
- **Development:** data pipelines, better news coverage, performance on the globe
- **Content:** clearer explanations, more languages

If that sounds interesting, open an issue here or write to **bluepeakfina@gmail.com**. Feedback on the site itself is just as welcome.

---

Made by Ian Amado · [Blue Peak AI & Finance Solutions](mailto:bluepeakfina@gmail.com)
