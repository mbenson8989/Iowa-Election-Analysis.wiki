# Bottom-Up Reverse Math

> **\*2026 figures are unofficial and not certified by the Iowa Secretary of State.** The State Canvass has not been completed. On the SOS results site (election 127077, last updated 11/19/2026 11:01:36 AM CST), 98 of 99 counties show certified county results; Van Buren does not. Governor race unless a page says otherwise. Votes are votes for the Democratic candidate, not a count of registered Democrats who voted. Registration is the Iowa SOS Nov 1 report for each year (active + inactive). These pages measure a pattern; they make no claim about intent, fraud or cause.

The same arithmetic at three levels, from one county up to the whole state, then solved backward for implied extra votes. Ballots denominator (Democratic governor votes ÷ total ballots cast). The method comes from the [Cedar County Audit](https://github.com/mbenson8989/Nebraska-Election-Analysis-/wiki/Cedar-Audit) in Nebraska.

## Step 1: Dubuque County

| Step | Value |
|---|---|
| Democratic vote share | 40.25% (2022) → 56.00%* (2026): **+15.75 points*** |
| Democratic registration share | 38.16% → 34.06%: **−4.10 points** |
| ΔG = vote-share growth − registration-share change | 15.75 − (−4.10) = **+19.85 points*** |
| Reverse step: ΔG − registration-share loss | 19.85 − 4.10 = 15.75 (the residual) |
| Implied extra votes | 24,679* − 40.25% × 44,072* = **about +6,940*** |
| Registration-scaled gap (the Nebraska wiki's "gap in votes" line, for comparison) | 24,679* − 15,774 × (23,494 ÷ 27,207) = about +11,058* |

## Step 2: the six largest counties

Largest to smallest population.

| County | Population | Dem reg 2022 → 2026 | Dem gov votes 2022 → 2026* | Ballots 2022 → 2026* | Vote-share growth* (pts) | Registration-share change (pts) | ΔG* (pts) | Implied extra votes* |
|---|---|---|---|---|---|---|---|---|
| Polk | 516,546 | 137,412 → 130,118 | 100,312 → 148,009 | 192,318 → 224,418 | +13.79 | −2.65 | +16.45 | +30,954 |
| Linn | 232,028 | 61,472 → 57,064 | 47,539 → 70,131 | 94,129 → 107,512 | +14.73 | −2.38 | +17.11 | +15,833 |
| Scott | 175,259 | 43,092 → 38,408 | 27,530 → 42,971 | 64,012 → 74,108 | +14.98 | −1.88 | +16.85 | +11,099 |
| Johnson | 160,044 | 56,723 → 55,846 | 43,686 → 60,766 | 64,023 → 77,575 | +10.10 | −2.29 | +12.39 | +7,833 |
| Black Hawk | 131,532 | 33,374 → 29,172 | 21,585 → 33,464 | 47,514 → 53,181 | +17.50 | −2.66 | +20.16 | +9,305 |
| Dallas† | 118,457 | 20,828 → 22,753 | 19,272 → 33,305 | 44,867 → 56,324 | +16.18 | −0.91 | +17.09 | +9,112 |

ΔG is positive in all six (+12.39 to +20.16\*). 5 of the six largest counties are below the statewide median ΔG (+19.35\*); Johnson is the lowest of the six.

† Dallas gained registered Democrats (20,828 → 22,753), so under the Nebraska rule it is a non-loss county and gets raw numbers only. Its residual is shown for completeness and is included in the statewide sums, because its registration *share* still fell (−0.91 points).

## Step 3: all 99 counties

| Group | Counties | Dem vote share | Dem registration share | Vote-share growth* | Reg-share change | Pooled ΔG* | County median ΔG* (range) | Implied extra votes* |
|---|---|---|---|---|---|---|---|---|
| Six largest counties | 6 | 51.28% → 65.53%\* | 39.11% → 36.82% | +14.24 | −2.29 | +16.53 | +16.97 (+12.39 to +20.16) | +84,135 |
| Other counties | 93 | 30.82% → 46.99%\* | 26.19% → 23.03% | +16.16 | −3.16 | +19.32 | +19.54 (+10.86 to +26.73) | +125,999 |
| All Iowa counties | 99 | 39.25% → 54.94%\* | 31.41% → 28.76% | +15.69 | −2.65 | +18.34 | +19.35 (+10.86 to +26.73) | +210,134 |

ΔG is positive in all 99 counties. The six largest counties moved a little less than the rest of the state (pooled ΔG +16.53\* vs +19.32\*). County size explains almost none of the spread (R² = 0.018 against log population).

## Solving backward: implied extra votes (hypothesis)

For each county, implied extra votes = 2026 Democratic votes − (2022 Democratic share of ballots × 2026 ballots). That is how many more Democratic votes the county cast than it would have at its 2022 share on 2026 turnout.

| Measure | Votes |
|---|---|
| Sum of the 99 county figures | 210,134* |
| Statewide, pooled: (54.94% − 39.25%) × 1,382,511 ballots | 216,921* |
| Raw rise in Democratic votes | +276,620* = 216,921 share gain + 59,699 from more ballots at the 2022 share |
| Offset need for the 2.65-point registration-share decline: switched / added votes | 36,573 / 76,666 |
| Same, with a 1-point cushion | 50,398 / 103,478 |
| Same, with a 2-point cushion | 64,223 / 129,211 |

Offset need: switched votes = s × N; added votes = s × N ÷ (1 − p + s), where s is the registration-share decline (plus any cushion), N is 2026 ballots and p is the 2026 Democratic share of ballots. The pooled statewide figure, 216,921\*, is 1.68 to 5.93 times the offset need.

> **Hypothesis label.** Turning the residual into "implied extra votes" and calling them injected, switched or offset votes is a hypothesis the arithmetic cannot test. The same number reflects candidate choice, crossover voting, turnout changes and any other cause. Candidate votes are not turnout, and registered Democrats are not the only people who vote for Democrats.

## What the arithmetic cannot tell you

- **The control cycle looks the same.** Run on 2018→2022, the same residual has SD 2.52 (vs 2.47\* now; Brown-Forsythe p = 0.62). A tight, near-uniform residual is what a statewide swing produces; in 2018→2022 it ran the other way, with G falling in all 99 counties.
- **The swing was near-uniform.** 83 of 99 county residuals are within 3 points of the median (+16.40\*).
- **2026 is unofficial.** These totals come from the SOS results site and will be re-run after the State Canvass.

![Residual bars by population](https://raw.githubusercontent.com/mbenson8989/Iowa-Election-Analysis/main/graphics/IA_Residual_Bars_by_Population.png)

*Residual (ΔG minus registration-share loss) for all 99 counties, largest to smallest population.*

---
**Related:** [Locked Iowa Formula](Locked-Iowa-Formula) · [Floor and Ceiling Counties](Floor-and-Ceiling) · [Graphs](Graphs) · [Home](Home)
