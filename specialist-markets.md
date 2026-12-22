# IMD PICKS — Stage 2 markets specialist

**Tier 3 · Market check 2026-12-22T19:57Z · events start 2026-12-23 UTC.**

## Scope, evidence status, and terminology

This is the market-selection input to the final reviewer, not a bet slip. It reuses the event-specific statistical facts and model probabilities in [Stage 1](specialist-stats.md); a probability is an estimate, while a quoted line/price is an observed sportsbook fact. “Not observed” means exactly that: it is not an assumed consensus, opening price, or unavailable-market determination.

All 14 forecasts below are **FORECAST ONLY**. No value grade is assigned here: the final reviewer alone rates value. Prices and settlement rules need to match the exact selection before an EV-led recommendation can be considered; no outcome is guaranteed.

**Confidence** is evidence quality from Stage 1. **Risk** is selection-specific uncertainty (especially unconfirmed lineups, an unmatched line, and a single-source or stale quote); it is not confidence or value. “p” is the Stage 1 full-win probability unless marked *inference* in event 14.

## Market search log

Two books were attempted, without login, geo circumvention, or paywall bypass.

| Book | What was tried | Result | What it establishes |
|---|---|---|---|
| BetMGM | NHL game markets; NBA game markets and player points/rebounds/assists | Three dated, publicly readable event articles supplied the snapshot below. | Availability and both sides only for the rows shown; not a current executable quote. |
| DraftKings | NHL game-lines board and published hockey rules | Direct public board request returned HTTP 403/access denied; its search result exposed market labels but no verifiable prices. | Price, line, availability, and movement for every requested event: **not observed**. No use was made of the inaccessible board. |

At least three permitted market types were checked: NHL puck line and full-game total; NBA spread, full-game total, moneyline, and player points/rebounds/assists. NHL BTTS and other excluded/obscure markets were not used.

## Observed quote ledger

These are the only event prices recorded in this report. Each row has all sides from one BetMGM article, one full-game period, and its displayed line. The article timestamps are published as Dec. 22 (without a timezone); the research access time is the timestamp at the top of this report. The source does not disclose an opening line or prior price, so **movement is not observed** for every row.

| Event | Book / source | Market (full game) | All displayed sides | Movement |
|---|---|---|---|---|
| STL–TBL | [BetMGM article](https://sports.betmgm.com/en/blog/nhl/blues-lightning-prediction-odds-picks-dec-22-2026-jaa/) | Puck line | STL +1.5 −135; TBL −1.5 +110 | Not observed |
| STL–TBL | same source | Total 6 | Over +100; Under −120 | Not observed |
| STL–TBL | same source | Moneyline | Both sides shown as N/A | Not observed / no price |
| SJS–SEA | [BetMGM article](https://sports.betmgm.com/en/blog/nhl/sharks-kraken-prediction-odds-picks-dec-22-2026-jaa/) | Puck line | SJS −1.5 +180; SEA +1.5 −220 | Not observed |
| SJS–SEA | same source | Total 6.5 | Over +110; Under −135 | Not observed |
| SJS–SEA | same source | Moneyline | Both sides shown as N/A | Not observed / no price |
| DAL–GSW | [BetMGM article](https://sports.betmgm.com/en/blog/nba/mavericks-warriors-player-prop-bets-picks-nba-dec-22-jaa/) | Spread | DAL +3.5 −112; GSW −3.5 −105 | Not observed |
| DAL–GSW | same source | Total 227.5 | Over −110; Under −108 | Not observed |
| DAL–GSW | same source | Moneyline | DAL +130; GSW −155 | Not observed |
| DAL–GSW | same source | Player points | Flagg O/U 27.5: −120/−111; Green O/U 5.5: +105/−140 | Not observed |
| DAL–GSW | same source | Player rebounds | Gafford O/U 6.5: −150/+110; Flagg O/U 7.5: +100/−135 | Not observed |
| DAL–GSW | same source | Player assists | Flagg O/U 8.5: −130/−105; Gafford O/U 1.5: −115/−115 | Not observed |

The article sources, rather than a live account board, are deliberately described as a dated snapshot. They are attributable evidence that the displayed lines existed in the published article; they do not prove that the price remains offered in a reader’s jurisdiction.

## Settlement-rule check

The observed-book rules support the full-game convention used only where BetMGM is the quoted source. BetMGM says NBA results are official after 43 minutes; full-game spread, moneyline, and total count overtime unless the market says “Regular Time.” Its basketball props also count overtime unless stated otherwise, and a player must play for action. [BetMGM basketball rules, pp. 24–25](https://massgaming.com/wp-content/uploads/BetMGM-House-Rules-11.5.26.pdf#page=24)

For US pro hockey, BetMGM says results are official after 55 minutes; full-game puck line, moneyline, and totals include overtime unless marked regular time, and a shootout adds one goal to the winner and game total. A whole-number total can push; that settlement state must be included before EV is computed. [BetMGM hockey rules, pp. 66–67](https://massgaming.com/wp-content/uploads/BetMGM-House-Rules-11.5.26.pdf#page=66)

DraftKings’ event-specific rules and the exact book/market for its inaccessible board were not verified, so no DraftKings selection is carried forward.

## Event forecasts

### 1. St. Louis Blues at Tampa Bay Lightning

**Primary — Game total under 6.5** · p 57.6% · confidence **MODERATE** · risk **HIGH** · price at 6.5: **not observed**.  
**Runner-up — Tampa Bay moneyline** · p 61.4% · confidence **MODERATE** · risk **HIGH** · price: **not observed**.

Tampa Bay’s better five-on-five xG share and St. Louis’s back-to-back support the total/winner ordering. The observed BetMGM total is 6 rather than the 6.5 model reference, and its moneyline was N/A, so neither p is matched to a price. [Stage 1 evidence](specialist-stats.md#1-st-louis-blues-vs-tampa-bay-lightning)

### 2. Boston Bruins at New York Islanders

**Primary — Game total under 6.5** · p 55.0% · confidence **LOW** · risk **HIGH** · price: **not observed**.  
**Runner-up — Boston moneyline** · p 51.4% · confidence **LOW** · risk **HIGH** · price: **not observed**.

Varlamov’s positive season GSAx and New York’s sub-50% five-on-five xG share provide the under signal. Boston’s starting-goalie status was unresolved and neither exact market/price was verified. [Stage 1 evidence](specialist-stats.md#2-boston-bruins-vs-new-york-islanders)

### 3. New Jersey Devils at New York Rangers

**Primary — Game total over 5.5** · p 64.3% · confidence **MODERATE** · risk **MEDIUM** · price: **not observed**.  
**Runner-up — New Jersey moneyline** · p 52.3% · confidence **MODERATE** · risk **HIGH** · price: **not observed**.

New Jersey’s stronger chance share and the identified goalie matchup support the total first. The Rangers’ home record narrows the winner margin, and no exact-event line was checked. [Stage 1 evidence](specialist-stats.md#3-new-jersey-devils-vs-new-york-rangers)

### 4. Buffalo Sabres at Pittsburgh Penguins

**Primary — Game total over 5.5** · p 60.5% · confidence **LOW** · risk **HIGH** · price: **not observed**.  
**Runner-up — Buffalo moneyline** · p 53.3% · confidence **LOW** · risk **HIGH** · price: **not observed**.

Buffalo’s recent form and the projected scoring means support an over before the near-even winner. Buffalo’s expected goalie was not confirmed, and market availability/pricing was not verified. [Stage 1 evidence](specialist-stats.md#4-buffalo-sabres-vs-pittsburgh-penguins)

### 5. Montreal Canadiens at Columbus Blue Jackets

**Primary — Montreal team total over 2.5** · p 68.7% · confidence **MODERATE** · risk **MEDIUM** · price: **not observed**.  
**Runner-up — Montreal moneyline** · p 66.0% · confidence **MODERATE** · risk **MEDIUM** · price: **not observed**.

Montreal’s positive five-on-five share, road results, and rest advantage support three goals. Columbus’s goalie may change and the team-total settlement/price at this line were not verified. [Stage 1 evidence](specialist-stats.md#5-montreal-canadiens-vs-columbus-blue-jackets)

### 6. Toronto Maple Leafs at Detroit Red Wings

**Primary — Game total under 6.5** · p 59.2% · confidence **MODERATE** · risk **MEDIUM** · price: **not observed**.  
**Runner-up — Detroit moneyline** · p 58.9% · confidence **MODERATE** · risk **MEDIUM** · price: **not observed**.

Both sides’ sub-50% five-on-five xG shares and Toronto’s back-to-back support the under. Detroit’s goalie estimate is based on six appearances, and no offered line was observed. [Stage 1 evidence](specialist-stats.md#6-toronto-maple-leafs-vs-detroit-red-wings)

### 7. Winnipeg Jets at Nashville Predators

**Primary — Nashville team total over 2.5** · p 63.5% · confidence **LOW** · risk **HIGH** · price: **not observed**.  
**Runner-up — Nashville moneyline** · p 53.4% · confidence **LOW** · risk **HIGH** · price: **not observed**.

Nashville’s recent results and Winnipeg’s weaker five-on-five share support the team-total preference. Winnipeg’s starter was only expected, and neither the team-total nor moneyline was verified at a book. [Stage 1 evidence](specialist-stats.md#7-winnipeg-jets-vs-nashville-predators)

### 8. Calgary Flames at Dallas Stars

**Primary — Game total under 6.5** · p 59.5% · confidence **MODERATE** · risk **MEDIUM** · price: **not observed**.  
**Runner-up — Dallas moneyline** · p 56.7% · confidence **MODERATE** · risk **MEDIUM** · price: **not observed**.

Oettinger’s season GSAx, Dallas’s penalty kill, and Calgary’s weak five-on-five share support the under. Dallas’s changed forward mix limits the season-rate inference and no exact price was observed. [Stage 1 evidence](specialist-stats.md#8-calgary-flames-vs-dallas-stars)

### 9. Los Angeles Kings at Minnesota Wild

**Primary — Game total under 6.5** · p 56.0% · confidence **MODERATE** · risk **MEDIUM** · price: **not observed**.  
**Runner-up — Minnesota moneyline** · p 55.1% · confidence **MODERATE** · risk **HIGH** · price: **not observed**.

Minnesota’s home record and five-on-five advantage support the winner alternative, while Wallstedt supports the under. Recent goalie results and no observed market line keep both forecasts conditional. [Stage 1 evidence](specialist-stats.md#9-los-angeles-kings-vs-minnesota-wild)

### 10. San Jose Sharks at Seattle Kraken

**Primary — Game total over 5.5** · p 61.3% · confidence **LOW** · risk **HIGH** · price at 5.5: **not observed**.  
**Runner-up — Seattle moneyline** · p 57.7% · confidence **LOW** · risk **HIGH** · price: **not observed**.

Both teams’ negative five-on-five xG balance supports an over, with Seattle’s venue edge supporting the runner-up. The observed BetMGM total was 6.5 rather than 5.5 and listed no moneyline price, while both starter assignments were unconfirmed. [Stage 1 evidence](specialist-stats.md#10-san-jose-sharks-vs-seattle-kraken)

### 11. Vegas Golden Knights at Anaheim Ducks

**Primary — Game total over 5.5** · p 60.5% · confidence **LOW** · risk **HIGH** · price: **not observed**.  
**Runner-up — Anaheim moneyline** · p 61.6% · confidence **LOW** · risk **HIGH** · price: **not observed**.

Anaheim’s power play, rest edge, and the reported goalie figures support the scoring angle. Hart’s status differed between reports and the exact game prices were not checked. [Stage 1 evidence](specialist-stats.md#11-vegas-golden-knights-vs-anaheim-ducks)

### 12. Toronto Raptors at Washington Wizards

**Primary — Game total under 229.5** · p 57.2% · confidence **LOW** · risk **HIGH** · price: **not observed**.  
**Runner-up — Washington moneyline** · p 52.3% · confidence **LOW** · risk **HIGH** · price: **not observed**.

Washington’s low estimated offensive rating and Toronto’s pace support the under. Poeltl and Johnson were unresolved, and neither exact NBA market was price-verified. [Stage 1 evidence](specialist-stats.md#12-toronto-raptors-vs-washington-wizards)

### 13. Detroit Pistons at Oklahoma City Thunder

**Primary — Game total under 225.5** · p 55.0% · confidence **LOW** · risk **HIGH** · price: **not observed**.  
**Runner-up — Oklahoma City moneyline** · p 52.1% · confidence **LOW** · risk **HIGH** · price: **not observed**.

Detroit’s defensive rating and the absence of its high-usage lead creator support the under. Depleted rotations and no checked price leave the close winner estimate unsuitable for a value decision. [Stage 1 evidence](specialist-stats.md#13-detroit-pistons-vs-oklahoma-city-thunder)

### 14. Dallas Mavericks at Golden State Warriors

**Primary — Game total under 227.5** · p 53.9% *inference* · confidence **LOW** · risk **HIGH** · BetMGM price −108; implied p 51.9%; EV +3.8% *math only, no value grade*.  
**Runner-up — Golden State −3.5 spread** · p 50.6% *inference* · confidence **LOW** · risk **HIGH** · BetMGM price −105; implied p 51.2%; EV −1.3% *math only, no value grade*.

Golden State’s home split and the Stage 1 expected total of 225.7 support these two observed full-game market checks. Curry, Green, and Marshall were questionable, so the exact-line inference cannot substitute for a final availability check. [Stage 1 evidence](specialist-stats.md#14-dallas-mavericks-vs-golden-state-warriors)

For transparency, the event-14 inference applies Stage 1’s stated normal residual standard deviations to its expected score: under 227.5 is \(\Phi((227.5-225.7)/18.5)=53.9\%\), and GSW −3.5 is \(\Phi((3.7-3.5)/13.5)=50.6\%\), where 3.7 is the Stage 1 expected Golden State margin. American-price conversions are decimal 1.9259 and 1.9524, respectively; implied probability is \(1/\mathrm{odds}\), and EV is \(p\times\mathrm{odds}-1\). Neither market has a push at its half-point line. This is a reproducible mathematical inference from the supplied model, not an independently calibrated probability or a value verdict.

## Unanswered questions and handoff

- No price, exact line, or book availability was observed for 11 events; the two observed NHL totals do not match their Stage 1 reference thresholds.
- Opening prices and market movement are not observed for every event. A later reviewer should capture a fresh, legal, same-book snapshot before using any price-dependent calculation.
- Final NHL starters and the listed NBA questionable players can materially alter the forecasts. Event 14 in particular needs a final availability recheck before the mathematical EV is relied on.
- DraftKings comparison pricing and event-specific settlement were not available from this environment; this report did not infer them from generic labels or another book.

## Agent

**Role** — One markets specialist completed Stage 2, using the existing Stage 1 statistics report and publicly readable sportsbook materials. No separate price agent or final reviewer ran.

**Checks performed** — The specialist attempted two books, logged the access failure, checked more than three allowed market types (including non-winner markets), retained both sides/line/period for every observed quote, and read the quoted book’s relevant settlement rules. The limited snapshot supports market research only; it does not establish current availability or a recommendation.
