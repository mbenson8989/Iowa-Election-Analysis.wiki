# Iowa 2022 vs 2026 Governor Race: ΔG Method

**Version 1 (draft), built Nov 19 2026 11:11 CST. Not yet published.**

> **\*2026 figures are unofficial and not certified by the Iowa Secretary of State.** The State Canvass has not been completed. On the SOS results site (election 127077, last updated 11/19/2026 11:01:36 AM CST), 98 of 99 counties show certified county results; Van Buren does not. Governor race unless a page says otherwise. Votes are votes for the Democratic candidate, not a count of registered Democrats who voted. Registration is the Iowa SOS Nov 1 report for each year (active + inactive). These pages measure a pattern; they make no claim about intent, fraud or cause.

Method developed by Morissa Benson (CD3 Vice Chair, Nebraska GOP). It began with her [Cedar County Audit](https://github.com/mbenson8989/Nebraska-Election-Analysis-/wiki/Cedar-Audit) on the [Nebraska Election Analysis wiki](https://github.com/mbenson8989/Nebraska-Election-Analysis-/wiki), the origin of the ΔG method and the reverse step used here. This wiki applies the same arithmetic, unchanged, to all 99 Iowa counties. Data: Iowa Secretary of State (SOS) 2022 State Canvass Summary and turnout report, the SOS election-results site for 2026, and SOS voter-registration counts published on the Iowa Data Hub; population from the Census Bureau. Compiled 19 Nov 2026.

**New here? Start with the [README](README).** &nbsp;|&nbsp; **[Resources](Resources): the Attorney General letter, 99 county auditor letters, voting equipment, and shareable graphics.**

## Contents

Start with the Cedar County audit in Nebraska. That is where the method began. The Iowa pages then build up from one county (Dubuque) to the six largest counties, to all 99 counties, and to the formula.

1. [Cedar County Audit](https://github.com/mbenson8989/Nebraska-Election-Analysis-/wiki/Cedar-Audit) (Nebraska wiki): where the method started
2. [Bottom-Up Reverse Math](Reverse-Math): Dubuque → the six largest counties → all 99 counties, then solved backward for implied extra votes
3. [Locked Iowa Formula](Locked-Iowa-Formula): the equation, with a blank fill-in template
4. [Floor and Ceiling Counties](Floor-and-Ceiling): the counties at the top and bottom of ΔG
5. [Graphs](Graphs): slope chart, ΔG by population, stacked bars, paired bars, residual charts, scatter
6. [Iowa County PDF Information](Iowa-County-PDF-Information): all 99 counties — registration, Democratic governor votes and total ballots, 2022 vs 2026\*

## Statewide at a glance

| Measure | 2022 | 2026* | Change |
|---|---|---|---|
| Democratic registration (Nov 1, active + inactive) | 701,861 | 626,861 | −75,000 (−10.7%) |
| Democratic governor votes | 482,950 | 759,570* | +276,620* (+57.3%) |
| Total ballots | 1,230,416 | 1,382,511* | +152,095* (+12.4%) |
| Democratic share of ballots (S) | 39.25% | 54.94%* | +15.69 pts* |
| Democratic registration share (R) | 31.41% | 28.76% | −2.65 pts |
| G = S − R | +7.84 | +26.18* | ΔG +18.34* |

## County results in brief

- **ΔG rose in all 99 counties.** Median ΔG is +19.35\* (about +19.4), with a range from +10.86\* (Lyon) to +26.73\* (Crawford). 71 of 99 counties are within 3 points of the median.
- **Residual after the registration-loss step** (ΔG minus the registration-share decline): median +16.40\*, positive in all 99 counties, 83 of 99 within 3 points of the median.
- **Solved backward (hypothesis):** the residuals add up to 210,134\* implied extra votes across the 99 counties (216,921\* on the pooled statewide numbers). These are the votes a hypothesis of added or switched votes would have to account for, not votes shown to be improper. See [Bottom-Up Reverse Math](Reverse-Math).
- **Ceiling and floor:** 88 of 99 counties have ΔG above 15. The top five are Crawford, Chickasaw, Davis, Buena Vista, Wayne; the floor (most Republican baseline) is Sioux, Lyon, Osceola, O'Brien. See [Floor and Ceiling Counties](Floor-and-Ceiling).

## Read this before using the numbers

- **The swing was large and close to uniform.** Iowa's counties moved together, so most of them clear the Nebraska ceiling test. The ceiling counties are the top of one continuous spread, not a separate group.
- **The 2018→2022 control cycle is just as tight.** The same formula run on 2018→2022 (official both years) gives a residual spread of SD 2.52, against 2.47\* for 2022→2026 (Brown-Forsythe p = 0.62). In that cycle G fell in all 99 counties (median ΔG −8.59). A uniform residual by itself is what an ordinary statewide swing looks like.
- **A residual is not evidence of altered votes.** Candidate choice, crossover voting by Republicans and no-party voters, turnout differences, and registration-list maintenance all move these numbers. The arithmetic cannot separate them.
- **2026 is unofficial.** Every 2026 figure is marked \* and will be re-run after the State Canvass.

---
**Related:** [Bottom-Up Reverse Math](Reverse-Math) · [Locked Iowa Formula](Locked-Iowa-Formula) · [Floor and Ceiling Counties](Floor-and-Ceiling) · [Graphs](Graphs) · [Cedar County Audit (Nebraska)](https://github.com/mbenson8989/Nebraska-Election-Analysis-/wiki/Cedar-Audit)
