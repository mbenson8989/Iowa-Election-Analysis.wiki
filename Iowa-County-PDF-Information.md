# Iowa County PDF Information

**[Download the 99-county numbers (PDF, 3 pages)](https://raw.githubusercontent.com/mbenson8989/Iowa-Election-Analysis/main/Iowa_99_County_Democratic_Registration_and_Vote_Change.pdf)**

[View the PDF on GitHub](https://github.com/mbenson8989/Iowa-Election-Analysis/blob/main/Iowa_99_County_Democratic_Registration_and_Vote_Change.pdf)

> **\*2026 figures are unofficial and not certified by the Iowa Secretary of State.** The State Canvass has not been completed. On the SOS results site (election 127077, ENR v387276, last updated 11/19/2026 11:01:36 AM CST), 98 of 99 counties show certified county results; Van Buren does not. Votes are votes for the Democratic governor candidate, not a count of registered Democrats who voted. Registration is the Iowa SOS Nov 1 report for each year (active + inactive). These numbers measure a pattern; they make no claim about intent, fraud or cause.

## What the numbers show

The PDF is one table covering all 99 Iowa counties in the governor race, 2022 vs 2026\*. For each county it gives:

- **Democratic share of registration, 2026:** registered Democrats ÷ all registered voters (Nov 1, 2026, active + inactive)
- **Democratic registration:** Nov 1, 2022 and Nov 1, 2026, with the change as a number and a percent
- **Democratic governor votes:** 2022 and 2026\*, with the change as a number and a percent of the 2022 total
- **Total ballots:** 2022 and 2026\*, with the change as a number and a percent

Counties are sorted by 2026 Democratic share of registration, highest first, so Johnson comes first (47.4%). Polk has the most registered Democrats. This page is the one place in this wiki not sorted by population.

The last row is the statewide total: each count is the sum of the 99 counties. The statewide share is total Democratic registration ÷ total registration, and the percent changes are computed from those totals, not as an average of the county percentages. Statewide, Democratic registration went from 701,861 to 626,861 (−75,000, −10.7%). Democratic governor votes went from 482,950 to 759,570\* (+276,620\*, +57.3%\*), and total ballots went from 1,230,416 to 1,382,511\* (+152,095\*, +12.4%\*). Democratic registration rose only in Dallas (highlighted in blue). Democratic governor votes did not fall in any Iowa county.

**Sources:** Iowa SOS 2022 State Canvass Summary (certified); Iowa SOS 2022 General Election Turnout Report (certified; Linn's 2022 ballots are the official 94,129); Iowa SOS county registration reports / Data Hub monthly voter registration totals by county as of Nov 1, 2022 and Nov 1, 2026 (active + inactive); Iowa SOS Election Night Results v387276, last updated 11/19/2026 11:01:36 AM CST (unofficial; State Canvass not complete; Van Buren not yet certified).

## How it was built

Every count was parsed from those raw Iowa Secretary of State files, not from a summary table. Democratic registration is active plus inactive. Shares and percent changes were recomputed from the integer counts. 2026 figures are flagged unofficial.

An independent verification script, on a separate code path from the PDF builder, reparsed the same raw source files, recomputed every cell, extracted the PDF text with `pdftotext -layout`, and compared every displayed cell at the precision shown. **1,400 cells checked, 1,400 passed, 0 failed** (99 counties plus the statewide row, 14 columns). The script also confirmed that all 99 counties are present and in the stated sort order, that the statewide counts equal the county sums, and that the statewide vote and ballot totals match the SOS canvass, turnout, and ENR grand totals. The 2022 statewide registration totals match the official CoNov22 report Totals row (Democratic active + inactive = 701,861; grand total 2,234,696). The 2026 Data Hub registration file has county rows only, so the 2026 statewide registration figures are the sums of those 99 official county rows. Linn's 2022 ballots are 94,129, the official turnout-report figure. If any cell had not matched, the PDF would not have been posted.

## Where it lives, and how to download it

- **Repo copy:** [https://github.com/mbenson8989/Iowa-Election-Analysis/blob/main/Iowa_99_County_Democratic_Registration_and_Vote_Change.pdf](https://github.com/mbenson8989/Iowa-Election-Analysis/blob/main/Iowa_99_County_Democratic_Registration_and_Vote_Change.pdf)
- **Raw download link:** [https://raw.githubusercontent.com/mbenson8989/Iowa-Election-Analysis/main/Iowa_99_County_Democratic_Registration_and_Vote_Change.pdf](https://raw.githubusercontent.com/mbenson8989/Iowa-Election-Analysis/main/Iowa_99_County_Democratic_Registration_and_Vote_Change.pdf)

The Nebraska 93-county PDF information page offers a raw GitHub download link and does not list a separate email address or request form. This page uses the same approach: download the PDF from the raw link above.

---
**Related:** [Home](Home) · [Start Here: README](README) · [Resources](Resources) · [Floor and Ceiling Counties](Floor-and-Ceiling) · [Bottom-Up Reverse Math](Reverse-Math) · [Graphs](Graphs) · [Locked Iowa Formula](Locked-Iowa-Formula)
