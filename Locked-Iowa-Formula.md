# Locked Iowa Formula

> **\*2026 figures are unofficial and not certified by the Iowa Secretary of State.** The State Canvass has not been completed. On the SOS results site (election 127077, last updated 11/19/2026 11:01:36 AM CST), 98 of 99 counties show certified county results; Van Buren does not. Governor race unless a page says otherwise. Votes are votes for the Democratic candidate, not a count of registered Democrats who voted. Registration is the Iowa SOS Nov 1 report for each year (active + inactive). These pages measure a pattern; they make no claim about intent, fraud or cause.

## The equation

- **S** (Democratic vote share) = Democratic governor votes ÷ total ballots cast × 100
- **R** (Democratic registration share) = Democratic registered voters ÷ total registered voters (active + inactive, SOS Nov 1 report) × 100
- **G** = S − R
- **ΔG** = G(2026) − G(2022) = (S2026 − S2022) − (R2026 − R2022)
- **Reverse step (registration-loss subtraction):** residual = ΔG − (R2022 − R2026) = S2026 − S2022, the vote-share growth left after subtracting the expected loss from the registration-share decline
- **Solved backward, implied extra votes:** D2026 − (S2022 ÷ 100) × ballots2026
- **Registration-scaled gap** (the Nebraska wiki's "gap in votes" line, for comparison only): D2026 − D2022 × (RegDem2026 ÷ RegDem2022)

**Denominator.** Total ballots cast: the SOS 2022 turnout report and the "Ballots Cast" column on the 2026 SOS results site. In 2022, total ballots equal the governor-race total including undervotes and overvotes in 99 of 99 counties. The current Nebraska pages divide by total votes in the governor race instead. On Iowa's numbers that alternative raises county ΔG by 0.23 points on average; this wiki uses ballots throughout.

## Iowa fitted equation

Ordinary least squares across all 99 counties:

```
Iowa equation: ΔG = 15.45 + 1.23 × (registration-share drop)
```

_n = 99, R² = 0.288; ballots denominator, active+inactive registration, 2026 unofficial ENR v387276._ This line describes the county pattern; it does not prove anything. The locked formula above uses a fixed 1:1 subtraction (residual = ΔG − registration-share drop). The fitted line is shown for comparison.

## Blank template

| Line | Item | 2022 | 2026* |
|---|---|---|---|
| 1 | Democratic governor votes | ______ | ______ |
| 2 | Total ballots cast | ______ | ______ |
| 3 | S = line 1 ÷ line 2 × 100 | ______ | ______ |
| 4 | Democratic registered voters, active + inactive (Nov 1 SOS report) | ______ | ______ |
| 5 | Total registered voters, active + inactive (Nov 1 SOS report) | ______ | ______ |
| 6 | R = line 4 ÷ line 5 × 100 | ______ | ______ |
| 7 | G = line 3 − line 6 | ______ | ______ |
| 8 | ΔG = G 2026 − G 2022 | | ______ |
| 9 | Registration-share change = R 2026 − R 2022 | | ______ |
| 10 | Did Democratic registration fall? (line 4: 2026 < 2022) | | Yes / No |
| 11 | If yes: residual = line 8 − \|line 9\| | | ______ |
| 12 | Implied extra votes = line 1 (2026) − line 3 (2022) ÷ 100 × line 2 (2026) | | ______ |
| 13 | Registration-scaled gap = line 1 (2026) − line 1 (2022) × (line 4 2026 ÷ line 4 2022) | | ______ |

## Rules for using this formula

1. **If a county lost Democratic registration, run the residual step.** Subtract the registration-share loss from ΔG (line 11) and solve backward for implied extra votes (line 12). In Iowa, 98 of 99 counties lost registered Democrats. The exception is Dallas (20,828 → 22,753), a **non-loss county**: report its raw numbers. Its registration *share* still fell (−0.91 points), so its line 11 equals its vote-share growth.
2. **The starting point is different in every state. Don't assume Nebraska's numbers carry over.** Iowa's statewide ΔG was +18.34\* and its county median +19.35\*. Compare Iowa counties with Iowa's own range, not with Nebraska's.
3. **Always pull out the ceiling and floor counties.** In Iowa the ceiling county is Crawford (+26.73\*) and the lowest ΔG is Lyon (+10.86\*). No Iowa county has a negative ΔG. See [Floor and Ceiling Counties](Floor-and-Ceiling).

**Terms used in this wiki** (full definitions on [Floor and Ceiling Counties](Floor-and-Ceiling#terminology)):
- **Ceiling counties**: the five largest ΔG (Crawford, Chickasaw, Davis, Buena Vista, Wayne).
- **Floor counties**: the most Republican baseline, the four lowest 2022 Democratic registration shares (Sioux, Lyon, Osceola, O'Brien).
- **Non-loss counties**: no Democratic registration loss (Dallas). Raw numbers only.

## Worked example: Dubuque

| Line | Item | 2022 | 2026* |
|---|---|---|---|
| 1 | Democratic governor votes | 15,774 | 24,679* |
| 2 | Total ballots cast | 39,191 | 44,072* |
| 3 | S | 40.25 | 56.00* |
| 4 | Democratic registered | 27,207 | 23,494 |
| 5 | Total registered | 71,290 | 68,970 |
| 6 | R | 38.16 | 34.06 |
| 7 | G | +2.09 | +21.93* |
| 8 | ΔG | | +19.85* |
| 9 | Registration-share change | | −4.10 |
| 10 | Registration fell? | | Yes |
| 11 | Residual | | 15.75* |
| 12 | Implied extra votes | | +6,940* |
| 13 | Registration-scaled gap | | +11,058* |

---
**Related:** [Bottom-Up Reverse Math](Reverse-Math) · [Floor and Ceiling Counties](Floor-and-Ceiling) · [Cedar County Audit (Nebraska)](https://github.com/mbenson8989/Nebraska-Election-Analysis-/wiki/Cedar-Audit) · [Home](Home)
