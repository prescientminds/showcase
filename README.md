# Prescient Minds — Showcase

Screenshots and notes on things we've built. The code for each project lives in private repositories; this repo holds pictures and links only.

---

## NBA Trade Mapper

**[nbatrademapper.com](https://www.nbatrademapper.com)**

Every NBA trade sets off a chain. A team trades a star for draft picks, those picks become players, and those players get traded again, sometimes for a decade or more. NBA Trade Mapper follows each chain to its end and scores every trade by the wins it eventually produced.

![Home page: search, a live trade ticker and the Explore rows](images/trade-mapper-home.jpg)

### Follow one trade all the way down

In July 2013 the Celtics sent Paul Pierce and Kevin Garnett to Brooklyn. Open that trade and the card lists what each side received, the draft picks those became, and a trade score: **Boston 76.4, Brooklyn 10.2**. The summary line reads *"BOS turned Paul Pierce + Kevin Garnett into Jayson Tatum, Jaylen Brown, Derrick White, Al Horford +18."*

<p align="center"><img src="images/trade-mapper-trade-card.jpg" width="360" alt="Celtics–Nets 2013 trade card with trade score and every asset each side received"></p>

The **Chain** view lays the same deal out as a lineage, from the 2013 trade at the root to degree 8, where the line reaches Nikola Vučević in 2026. Each band is an asset that moved, and its height is the value it produced downstream.

![Chain view of the Pierce/Garnett trade across eight degrees](images/trade-mapper-chain.jpg)

**Visualize** plots win shares season by season for the five years after a trade, with each team's win totals above and a FLIP marker where the winner changed.

<p align="center"><img src="images/trade-mapper-winshares.jpg" width="620" alt="Win shares by season after the trade, Nets vs. Celtics, with the flip in year 3"></p>

### Rankings across the whole league

The Explore pages rank trades from every era. The Heist Index sorts the most lopsided ones: the Robert Parish trade (271.6 win shares), Dirk Nowitzki for Robert Traylor (266.9), Kobe Bryant for Vlade Divac (248.8). Other lists cover Value Creation, the Trade-Down Ledger, Verdict Flips, Alchemists, Championship DNA, Blockbusters, Journeymen and the Road to a Championship.

![The Heist Index, ranked by downstream win shares](images/trade-mapper-heist-index.jpg)

### Also on the site

- **Trade Machine:** build a two-team or multi-team deal from current 2026-27 rosters and each team's draft picks, then see its five closest historical matches.
- **WNBA mode** behind the same search.
- **Four canvas themes** (Classic, Holo, 90s, Jam) and a share image for any trade.
- **[Methodology](https://www.nbatrademapper.com/methodology):** how trades are scored.

---

## More from the lab

The full project list is at **[prescientminds.github.io/praxis](https://prescientminds.github.io/praxis/)**.
