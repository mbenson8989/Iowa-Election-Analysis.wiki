# Resources

> **\*2026 figures are unofficial and not certified by the Iowa Secretary of State.** The State Canvass has not been completed. On the SOS results site (election 127077, last updated 11/19/2026 11:01:36 AM CST), 98 of 99 counties show certified county results; Van Buren does not. Governor race unless a page says otherwise. Votes are votes for the Democratic candidate, not a count of registered Democrats who voted. Registration is the Iowa SOS Nov 1 report for each year (active + inactive). These pages measure a pattern; they make no claim about intent, fraud or cause.

Every number comes from the Iowa Secretary of State: the 2022 State Canvass and turnout report, and the 2026 results (ENR v387276, unofficial). This page collects the documents, data sources, and laws behind the Iowa Election Analysis in one place. The analysis is one lens on a hypothesis of election manipulation. It is not proof of fraud.

## Letter to the Iowa Attorney General

A draft letter asking the Attorney General of Iowa to state publicly whether cast vote records, ballot images, and other electronic tabulation records are open to the public under Iowa Code chapter 22 after the canvass, or are closed by the sealed-ballot rule in Iowa Code § 50.12, and to help make sure 2026 election records are kept for the full twenty-two-month preservation period under Iowa Code § 50.19 and 52 U.S.C. § 20701. It cites the Guarantee Clause (U.S. Const. art. IV, § 4) and the Article II enforcement-duty language in Executive Order 14399. It is respectful and non-accusatory, and it presents the Iowa analysis as a hypothesis, not proof.

- [Download the Attorney General letter (PDF)](https://raw.githubusercontent.com/mbenson8989/Iowa-Election-Analysis/main/Iowa_Attorney_General_Letter.pdf)
- [Download the Attorney General letter (Word)](https://raw.githubusercontent.com/mbenson8989/Iowa-Election-Analysis/main/Iowa_Attorney_General_Letter.docx)

Every quotation in the letter was checked word for word against the official text of the statute, order, or page it quotes (Iowa Code 2026 on legis.iowa.gov, the National Archives, the Federal Register, govinfo.gov, and the Iowa Secretary of State). The date line is blank on purpose. Please confirm the addressee on [iowaattorneygeneral.gov](https://www.iowaattorneygeneral.gov/contact-us) before sending, because officials change.

## County auditor letters

In Iowa, each county's election official is the county auditor, acting as county commissioner of elections. Letters to Iowa's 99 county auditors, like the 254 county clerk letters on the Texas wiki, have not been drafted or uploaded yet. When they are, they will be posted here as a ZIP with `PDF` and `Word` folders.

## Iowa Secretary of State data sources

Every election number on this wiki comes from the Iowa Secretary of State (SOS):

- **All SOS results and statistics, 2000 to the present:** [SOS Election Results & Statistics](https://sos.iowa.gov/iowans/election-results-statistics), including official canvasses, turnout reports, and statistical reports for each election
- **2022 general election (official):** [Official Canvass by County for Governor/Lt. Governor (PDF)](https://sos.iowa.gov/elections/pdf/2022/general/govcanvsummary.pdf) and the [2022 General Election Turnout Report (PDF)](https://sos.iowa.gov/elections/pdf/2022/general/turnout.pdf), used for 2022 Democratic governor votes and total ballots
- **2026 general election (unofficial\*):** [SOS election night results site, election 127077](https://electionresults.iowa.gov/IA/127077/), ENR version 387276 ([detail report ZIP](https://electionresults.iowa.gov/IA/127077/387276/reports/detailtxt.zip)), used for 2026 Democratic governor votes and total ballots
- **Voter registration by county and party:** [SOS Voter Registration Totals by County](https://sos.iowa.gov/voter-registration-totals-county) (monthly reports; this wiki uses the Nov 1 report for each year, for example the [Nov 1, 2022 report (PDF)](https://sos.iowa.gov/elections/pdf/VRStatsArchive/2022/CoNov22.pdf)), plus the SOS's [monthly voter registration totals by county on the Iowa Data Hub](https://data.iowa.gov/catalog/dataset/1013) for Nov 1, 2026

County populations (used only to sort the tables) are [U.S. Census Bureau Vintage 2025 estimates](https://www2.census.gov/programs-surveys/popest/datasets/2020-2025/counties/totals/co-est2025-alldata.csv).

## County-level results

- [99-County Data (CSV)](https://raw.githubusercontent.com/mbenson8989/Iowa-Election-Analysis/main/data/iowa_wiki_99_counties_by_population.csv): Democratic governor votes, total ballots, and Democratic registration (active + inactive) for every county, 2022 vs 2026\*, with G, ΔG, residuals, and changes, largest county to smallest
- Choose any county on the [SOS 2026 results site](https://electionresults.iowa.gov/IA/127077/) to see its unofficial\* returns, or use the [SOS 2022 precinct results by county (Excel)](https://sos.iowa.gov/election-results-page-2022-general-precinct-vote-totals-county) and the [2022 Official Canvass by County for Governor (PDF)](https://sos.iowa.gov/elections/pdf/2022/general/govcanvsummary.pdf) for official 2022 returns
- A 99-county PDF and a page explaining its columns are being reviewed and will be added here once approved.

## Voting equipment by county

This table lists the in-person and absentee-ballot equipment Verified Voting records for each of Iowa's 99 counties. It is offered as background on how ballots are marked and counted. **Equipment information is context only. It is not evidence of wrongdoing, and a vendor name does not imply a problem with that county's results.**

Population figures are from the Iowa Election Analysis master county table (Census Vintage 2025) and are shown so the list can be read in the same largest-to-smallest order as the other Iowa county tables. Equipment comes from [Verified Voting's Verifier](https://verifiedvoting.org/verifier/), retrieved November 23, 2026, 7:46 PM CST (America/Chicago). Verified Voting's 2026 Iowa export is labeled _The Verifier - November 2026 / Iowa. Data as of November 23, 2026._ 2022 equipment from the same source is included in the downloadable CSV for comparison. The Verifier snapshot is not an official Iowa record.

**Source:** [Verified Voting Verifier](https://verifiedvoting.org/verifier/), public CSV download for Iowa (state FIPS 19), years 2026 and 2022, plus the public county API used by each Verifier county page. Retrieval date: November 23, 2026, 7:46 PM CST (America/Chicago).

### Statewide vendor summary (2026 election-day tabulators)

Counts below use the election-day tabulator Verified Voting lists for each county. Ballot-marking devices, poll books, and special-purpose military or space-flight channels are not counted as the election-day tabulator.

- **Unisyn:** 72 counties (72.7% of counties); population 1,920,159 (59.3% of the 99-county total of 3,238,387)
- **ES&S:** 21 counties (21.2% of counties); population 1,244,719 (38.4% of the 99-county total of 3,238,387)
- **Liberty Vote (Dominion):** 6 counties (6.1% of counties: Adair, Appanoose, Dickinson, Hardin, Lucas, Mitchell); population 73,509 (2.3% of the 99-county total of 3,238,387)

No county lists more than one election-day tabulator vendor in the 2026 Verifier data. Every county is listed as using hand-marked paper ballots and BMDs at assigned polling places, with optical scanners for counting.

The downloadable CSV also records each county's absentee-ballot tabulator, accessible ballot-marking device, poll book, 2022 tabulator equipment, and any notes.

### Download the full table

- CSV (all 99 counties and all columns): [IA_99_County_Voting_Equipment_VerifiedVoting.csv](https://raw.githubusercontent.com/mbenson8989/Iowa-Election-Analysis/main/IA_99_County_Voting_Equipment_VerifiedVoting.csv) (raw download link)

### Largest counties

The first 25 counties by population are shown here. The [full 99-county table](https://raw.githubusercontent.com/mbenson8989/Iowa-Election-Analysis/main/IA_99_County_Voting_Equipment_VerifiedVoting.csv) is in the CSV linked above.

| County | FIPS | Population | Marking method | ED tabulator vendor | ED tabulator equipment | Absentee tabulator equipment | Accessible device | Paper record / VVPAT | Software/firmware | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Polk | 19153 | 516546 | Hand marked paper ballots and BMDs | Unisyn | Unisyn OpenElect OVO (Hand-Fed Optical Scanner) | Unisyn OpenElect OVCS (Batch-Fed Optical Scanner) | Unisyn OpenElect OVI (Ballot Marking Device) | VVPAT: N/A (Verified Voting does not list a VVPAT for these systems) | Not listed by Verified Voting |  |
| Linn | 19113 | 232028 | Hand marked paper ballots and BMDs | ES&S | ES&S DS200 (Hand-Fed Optical Scanner) | ES&S DS950 (Batch-Fed Optical Scanner) | ES&S ExpressVote (Ballot Marking Device) | VVPAT: N/A (Verified Voting does not list a VVPAT for these systems) | Not listed by Verified Voting |  |
| Scott | 19163 | 175259 | Hand marked paper ballots and BMDs | ES&S | ES&S DS200 (Hand-Fed Optical Scanner) | ES&S DS450 (Batch-Fed Optical Scanner) | ES&S ExpressVote (Ballot Marking Device) | VVPAT: N/A (Verified Voting does not list a VVPAT for these systems) | Not listed by Verified Voting |  |
| Johnson | 19103 | 160044 | Hand marked paper ballots and BMDs | ES&S | ES&S DS300 (Hand-Fed Optical Scanner) | ES&S DS850 (Batch-Fed Optical Scanner) | ES&S ExpressVote (Ballot Marking Device) | VVPAT: N/A (Verified Voting does not list a VVPAT for these systems) | Not listed by Verified Voting | Election-day tabulator equipment changed from 2022: ES&S DS200 (Hand-Fed Optical Scanner). |
| Black Hawk | 19013 | 131532 | Hand marked paper ballots and BMDs | ES&S | ES&S DS200 (Hand-Fed Optical Scanner) | ES&S DS850 (Batch-Fed Optical Scanner) | ES&S ExpressVote (Ballot Marking Device) | VVPAT: N/A (Verified Voting does not list a VVPAT for these systems) | Not listed by Verified Voting |  |
| Dallas | 19049 | 118457 | Hand marked paper ballots and BMDs | Unisyn | Unisyn OpenElect OVO (Hand-Fed Optical Scanner) | Unisyn OpenElect OVCS (Batch-Fed Optical Scanner) | Unisyn OpenElect OVI (Ballot Marking Device) | VVPAT: N/A (Verified Voting does not list a VVPAT for these systems) | Not listed by Verified Voting |  |
| Woodbury | 19193 | 106649 | Hand marked paper ballots and BMDs | ES&S | ES&S DS200 (Hand-Fed Optical Scanner) | ES&S DS850 (Batch-Fed Optical Scanner) | ES&S ExpressVote (Ballot Marking Device) | VVPAT: N/A (Verified Voting does not list a VVPAT for these systems) | Not listed by Verified Voting |  |
| Story | 19169 | 101291 | Hand marked paper ballots and BMDs | Unisyn | Unisyn OpenElect FVS (Hand-Fed Optical Scanner) | Unisyn OpenElect OVCS (Batch-Fed Optical Scanner) | Unisyn OpenElect FVT (Ballot Marking Device) | VVPAT: N/A (Verified Voting does not list a VVPAT for these systems) | Not listed by Verified Voting | Election-day tabulator equipment changed from 2022: Unisyn OpenElect OVO (Hand-Fed Optical Scanner). |
| Dubuque | 19061 | 99381 | Hand marked paper ballots and BMDs | Unisyn | Unisyn OpenElect OVO (Hand-Fed Optical Scanner) | Unisyn OpenElect OVCS (Batch-Fed Optical Scanner) | Unisyn OpenElect OVI-VC (Ballot Marking Device) | VVPAT: N/A (Verified Voting does not list a VVPAT for these systems) | Not listed by Verified Voting |  |
| Pottawattamie | 19155 | 92996 | Hand marked paper ballots and BMDs | ES&S | ES&S DS200 (Hand-Fed Optical Scanner) | ES&S DS850 (Batch-Fed Optical Scanner) | ES&S ExpressVote (Ballot Marking Device) | VVPAT: N/A (Verified Voting does not list a VVPAT for these systems) | Not listed by Verified Voting |  |
| Warren | 19181 | 57331 | Hand marked paper ballots and BMDs | Unisyn | Unisyn OpenElect OVO (Hand-Fed Optical Scanner) | Unisyn OpenElect OVCS (Batch-Fed Optical Scanner) | Unisyn OpenElect OVI-VC (Ballot Marking Device) | VVPAT: N/A (Verified Voting does not list a VVPAT for these systems) | Not listed by Verified Voting |  |
| Clinton | 19045 | 46002 | Hand marked paper ballots and BMDs | ES&S | ES&S DS200 (Hand-Fed Optical Scanner) | ES&S DS850 (Batch-Fed Optical Scanner) | ES&S ExpressVote (Ballot Marking Device) | VVPAT: N/A (Verified Voting does not list a VVPAT for these systems) | Not listed by Verified Voting |  |
| Cerro Gordo | 19033 | 42372 | Hand marked paper ballots and BMDs | Unisyn | Unisyn OpenElect FVS (Hand-Fed Optical Scanner) | Unisyn OpenElect OVCS (Batch-Fed Optical Scanner) | Unisyn OpenElect FVT (Ballot Marking Device) | VVPAT: N/A (Verified Voting does not list a VVPAT for these systems) | Not listed by Verified Voting | Election-day tabulator equipment changed from 2022: Unisyn OpenElect OVO (Hand-Fed Optical Scanner). |
| Muscatine | 19139 | 41853 | Hand marked paper ballots and BMDs | ES&S | ES&S DS200 (Hand-Fed Optical Scanner) | ES&S DS450 (Batch-Fed Optical Scanner) | ES&S ExpressVote (Ballot Marking Device) | VVPAT: N/A (Verified Voting does not list a VVPAT for these systems) | Not listed by Verified Voting |  |
| Marshall | 19127 | 39890 | Hand marked paper ballots and BMDs | Unisyn | Unisyn OpenElect OVO (Hand-Fed Optical Scanner) | Unisyn OpenElect OVCS (Batch-Fed Optical Scanner) | Unisyn OpenElect OVI (Ballot Marking Device) | VVPAT: N/A (Verified Voting does not list a VVPAT for these systems) | Not listed by Verified Voting |  |
| Jasper | 19099 | 38153 | Hand marked paper ballots and BMDs | ES&S | ES&S DS300 (Hand-Fed Optical Scanner) | ES&S DS850 (Batch-Fed Optical Scanner) | ES&S ExpressVote (Ballot Marking Device) | VVPAT: N/A (Verified Voting does not list a VVPAT for these systems) | Not listed by Verified Voting | Election-day tabulator equipment changed from 2022: ES&S DS200 (Hand-Fed Optical Scanner). |
| Des Moines | 19057 | 38077 | Hand marked paper ballots and BMDs | Unisyn | Unisyn OpenElect OVO (Hand-Fed Optical Scanner) | Unisyn OpenElect OVO (Hand-Fed Optical Scanner) | Unisyn OpenElect OVI-VC (Ballot Marking Device) | VVPAT: N/A (Verified Voting does not list a VVPAT for these systems) | Not listed by Verified Voting |  |
| Webster | 19187 | 36838 | Hand marked paper ballots and BMDs | Unisyn | Unisyn OpenElect FVS (Hand-Fed Optical Scanner) | Unisyn OpenElect FVS (Hand-Fed Optical Scanner) | Unisyn OpenElect FVT (Ballot Marking Device) | VVPAT: N/A (Verified Voting does not list a VVPAT for these systems) | Not listed by Verified Voting | Election-day tabulator equipment changed from 2022: Unisyn OpenElect OVO (Hand-Fed Optical Scanner). |
| Sioux | 19167 | 36774 | Hand marked paper ballots and BMDs | Unisyn | Unisyn OpenElect OVO (Hand-Fed Optical Scanner) | Unisyn OpenElect OVCS (Batch-Fed Optical Scanner) | Unisyn OpenElect FVT (Ballot Marking Device) | VVPAT: N/A (Verified Voting does not list a VVPAT for these systems) | Not listed by Verified Voting |  |
| Wapello | 19179 | 35210 | Hand marked paper ballots and BMDs | ES&S | ES&S DS200 (Hand-Fed Optical Scanner) | ES&S DS200 (Hand-Fed Optical Scanner) | ES&S ExpressVote (Ballot Marking Device) | VVPAT: N/A (Verified Voting does not list a VVPAT for these systems) | Not listed by Verified Voting |  |
| Marion | 19125 | 34192 | Hand marked paper ballots and BMDs | Unisyn | Unisyn OpenElect OVO (Hand-Fed Optical Scanner) | Unisyn OpenElect OVO (Hand-Fed Optical Scanner) | Unisyn OpenElect OVI-VC (Ballot Marking Device) | VVPAT: N/A (Verified Voting does not list a VVPAT for these systems) | Not listed by Verified Voting |  |
| Lee | 19111 | 32306 | Hand marked paper ballots and BMDs | ES&S | ES&S DS200 (Hand-Fed Optical Scanner) | ES&S DS200 (Hand-Fed Optical Scanner) | ES&S ExpressVote (Ballot Marking Device) | VVPAT: N/A (Verified Voting does not list a VVPAT for these systems) | Not listed by Verified Voting |  |
| Boone | 19015 | 26799 | Hand marked paper ballots and BMDs | Unisyn | Unisyn OpenElect FVS (Hand-Fed Optical Scanner) | Unisyn OpenElect OVCS (Batch-Fed Optical Scanner) | Unisyn OpenElect FVT (Ballot Marking Device) | VVPAT: N/A (Verified Voting does not list a VVPAT for these systems) | Not listed by Verified Voting |  |
| Benton | 19011 | 26004 | Hand marked paper ballots and BMDs | Unisyn | Unisyn OpenElect OVO (Hand-Fed Optical Scanner) | Unisyn OpenElect OVO (Hand-Fed Optical Scanner) | Unisyn OpenElect FVT (Ballot Marking Device) | VVPAT: N/A (Verified Voting does not list a VVPAT for these systems) | Not listed by Verified Voting |  |
| Plymouth | 19149 | 25697 | Hand marked paper ballots and BMDs | Unisyn | Unisyn OpenElect OVO (Hand-Fed Optical Scanner) | Unisyn OpenElect OVO (Hand-Fed Optical Scanner) | Unisyn OpenElect OVI-VC (Ballot Marking Device) | VVPAT: N/A (Verified Voting does not list a VVPAT for these systems) | Not listed by Verified Voting |  |

### Gaps and what Verified Voting does not list

- **Software and firmware versions:** Verified Voting's public Iowa records include version fields on the county API, but those fields are empty for every machine in all 99 counties. Versions are shown in the table as "Not listed by Verified Voting." They were not inferred from anywhere else.
- **Post-election audit codes:** The county API also has fields for audit comprehensiveness, whether an audit is binding, and audit type. Those fields are blank for every Iowa county in this retrieval.
- **Missing election-day tabulator, missing absentee tabulator, or no accessible device listed:** none.
- **Hand-counted tabulation or DRE voting machines:** none.
- **Changes from 2022:** 21 counties list different election-day tabulator equipment than in 2022. In 13 (Cerro Gordo, Fremont, Greene, Hancock, Harrison, Mills, Montgomery, Story, Union, Webster, Winnebago, Wright, and Wayne) the 2026 record lists the Unisyn OpenElect FVS scanner. Wayne's 2022 record listed a Dominion ImageCast Precinct; the other 12 listed the Unisyn OpenElect OVO. Johnson and Jasper moved from the ES&S DS200 to the DS300. In the six Liberty Vote counties the model (ImageCast Precinct) is unchanged; only the vendor label changed from "Dominion" to "Liberty Vote (Dominion)."
- Every county also lists a fax option for certain military voters and a NASA TDRS web-portal option for individuals on space flights. Those are special-purpose channels, not the county's ordinary in-person or absentee tabulator, and are omitted from the vendor counts above.

Please treat this as a snapshot of Verified Voting's records as of the retrieval date. County equipment can change, and official questions about a county's system should be confirmed with the county auditor or the Iowa Secretary of State.

## Iowa laws cited in the Attorney General letter

| Law | What it covers | Official text |
|---|---|---|
| Iowa Code § 13.2 | Duties of the Attorney General, including written opinions on questions submitted by the General Assembly or "by any state officer, elective or appointive" (§ 13.2(1)(e)) | [Iowa Code § 13.2](https://www.legis.iowa.gov/docs/code/13.2.pdf) |
| Iowa Code § 22.1 | "Public records" includes "all records, documents, tape, or other information, stored or preserved in any medium, of or belonging to this state or any county" (§ 22.1(3)(a)) | [Iowa Code § 22.1](https://www.legis.iowa.gov/docs/code/22.1.pdf) |
| Iowa Code § 22.2 | "Every person shall have the right to examine and copy a public record" (§ 22.2(1)). A government body may not block access by contracting with a nongovernment body | [Iowa Code § 22.2](https://www.legis.iowa.gov/docs/code/22.2.pdf) |
| Iowa Code § 22.7 | The list of confidential public records. No paragraph names cast vote records, ballot images, or tabulator results files | [Iowa Code § 22.7](https://www.legis.iowa.gov/docs/code/22.7.pdf) |
| Iowa Code § 23.6 | The Iowa Public Information Board issues declaratory orders and informal advice on chapter 22 | [Iowa Code § 23.6](https://www.legis.iowa.gov/docs/code/23.6.pdf) |
| Iowa Code § 50.12 | Counted paper ballots are sealed and kept "for twenty-two months," and opened only for a recount, an election contest, a § 50.51 audit, or destruction | [Iowa Code § 50.12](https://www.legis.iowa.gov/docs/code/50.12.pdf) |
| Iowa Code § 50.14 | On election night, "the printed results and memory device of the voting equipment" are returned to the commissioner in a sealed envelope | [Iowa Code § 50.14](https://www.legis.iowa.gov/docs/code/50.14.pdf) |
| Iowa Code § 50.19 | Material from elections for federal offices, including ballots, registers, and absentee documents, is kept "for twenty-two months after the election" | [Iowa Code § 50.19](https://www.legis.iowa.gov/docs/code/50.19.pdf) |
| Iowa Code § 50.51 | Post-election audit (hand count) after each general election; audit reports to the Secretary of State within twenty days | [Iowa Code § 50.51](https://www.legis.iowa.gov/docs/code/50.51.pdf) |
| Iowa Code § 52.35 | Pre-election testing of tabulators. Test ballots and "the programs used for the counting procedure" are sealed and kept as long as the ballots | [Iowa Code § 52.35](https://www.legis.iowa.gov/docs/code/52.35.pdf) |
| 52 U.S.C. § 20701 | Federal rule: officers of election keep federal-election records and papers "for a period of twenty-two months" | [52 U.S.C. § 20701 (govinfo)](https://www.govinfo.gov/content/pkg/USCODE-2023-title52/html/USCODE-2023-title52-subtitleII-chap207-sec20701.htm) |
| SOS "Election Security in Iowa," Myth vs. Fact #16 | The SOS position that a cast vote record "is not generated in the course of conducting an election" in Iowa | [SOS page](https://sos.iowa.gov/voters/election-security-iowa) |

All Iowa Code text is from the Iowa Code 2026 on [legis.iowa.gov](https://www.legis.iowa.gov/law/iowaCode).

## Federal sources cited

- [U.S. Constitution](https://www.archives.gov/founding-docs/constitution-transcript): Article IV, § 4 (Guarantee Clause) and Article II, § 3 (Take Care)
- Executive Order 14399, "Ensuring Citizenship Verification and Integrity in Federal Elections," signed March 31, 2026, 91 Fed. Reg. 17125: [Federal Register](https://www.federalregister.gov/documents/2026/04/03/2026-06601/ensuring-citizenship-verification-and-integrity-in-federal-elections) · [official PDF](https://www.govinfo.gov/content/pkg/FR-2026-04-03/pdf/2026-06601.pdf)

## Latest Substack: Article 4 / Guarantee Clause

**[Latest Substack: Article 4 / Guarantee Clause — *The Burden Just Flipped*](https://moebenson.substack.com/p/the-burden-just-flipped)**

Published November 22, 2026, on [Morissa Benson's Substack](https://moebenson.substack.com/). The piece is about Article IV, Section 4 — the Guarantee Clause.

## All Graphics Folder

**[Open the Graphics Folder →](https://github.com/mbenson8989/Iowa-Election-Analysis/tree/main/graphics)**

Every graphic from the Iowa Election Analysis wiki is in this one folder, for viewing and download. The analysis charts still appear on [Graphs](Graphs), [Floor and Ceiling Counties](Floor-and-Ceiling), and [Bottom-Up Reverse Math](Reverse-Math). The shareable county and Guarantee Clause graphics are collected below, in compact lists, so this page stays easy to scan.

## Ten Iowa counties: the largest Democratic vote increases, 2022 to 2026

These ten counties had the largest percentage increases in Democratic governor votes from 2022 to 2026\*. The ranking is (2026 votes ÷ 2022 votes) − 1, one decimal place. Democratic governor votes rose in all 99 Iowa counties. These are the ten largest increases by that measure. Each graphic shows 2022 Democratic governor votes as a black bar and 2026\* votes as a yellow bar, with the percent increase between them. Each county graphic is 3840×2160.

| Rank | County | Dem governor votes 2022 | Dem governor votes 2026\* | Increase\* |
|---|---|---:|---:|---:|
| 1 | Osceola | 245 | 613\* | **+150.2%\*** |
| 2 | Crawford | 876 | 2,185\* | **+149.4%\*** |
| 3 | Sioux | 1,280 | 3,096\* | **+141.9%\*** |
| 4 | Buena Vista | 1,299 | 2,916\* | **+124.5%\*** |
| 5 | Plymouth | 1,643 | 3,611\* | **+119.8%\*** |
| 6 | O'Brien | 776 | 1,639\* | **+111.2%\*** |
| 7 | Wayne | 406 | 845\* | **+108.1%\*** |
| 8 | Sac | 754 | 1,568\* | **+108.0%\*** |
| 9 | Lyon | 534 | 1,087\* | **+103.6%\*** |
| 10 | Carroll | 1,854 | 3,760\* | **+102.8%\*** |

<details>
<summary>Top-10 county graphics and collage</summary>

[![Ten Iowa counties, Democratic vote increases 2022 to 2026](https://raw.githubusercontent.com/mbenson8989/Iowa-Election-Analysis/main/graphics/IA_top10_collage.png)](https://raw.githubusercontent.com/mbenson8989/Iowa-Election-Analysis/main/graphics/IA_top10_collage.png)

_All ten counties, ranked by the increase in Democratic governor votes, 2022 to 2026*._

| Graphic | Increase\* | View on GitHub | Download |
|---|---:|---|---|
| Collage, all ten counties | — | [View](https://github.com/mbenson8989/Iowa-Election-Analysis/blob/main/graphics/IA_top10_collage.png) | [Download](https://raw.githubusercontent.com/mbenson8989/Iowa-Election-Analysis/main/graphics/IA_top10_collage.png) |
| Osceola | +150.2%\* | [View](https://github.com/mbenson8989/Iowa-Election-Analysis/blob/main/graphics/IA_top10_01_Osceola.png) | [Download](https://raw.githubusercontent.com/mbenson8989/Iowa-Election-Analysis/main/graphics/IA_top10_01_Osceola.png) |
| Crawford | +149.4%\* | [View](https://github.com/mbenson8989/Iowa-Election-Analysis/blob/main/graphics/IA_top10_02_Crawford.png) | [Download](https://raw.githubusercontent.com/mbenson8989/Iowa-Election-Analysis/main/graphics/IA_top10_02_Crawford.png) |
| Sioux | +141.9%\* | [View](https://github.com/mbenson8989/Iowa-Election-Analysis/blob/main/graphics/IA_top10_03_Sioux.png) | [Download](https://raw.githubusercontent.com/mbenson8989/Iowa-Election-Analysis/main/graphics/IA_top10_03_Sioux.png) |
| Buena Vista | +124.5%\* | [View](https://github.com/mbenson8989/Iowa-Election-Analysis/blob/main/graphics/IA_top10_04_Buena_Vista.png) | [Download](https://raw.githubusercontent.com/mbenson8989/Iowa-Election-Analysis/main/graphics/IA_top10_04_Buena_Vista.png) |
| Plymouth | +119.8%\* | [View](https://github.com/mbenson8989/Iowa-Election-Analysis/blob/main/graphics/IA_top10_05_Plymouth.png) | [Download](https://raw.githubusercontent.com/mbenson8989/Iowa-Election-Analysis/main/graphics/IA_top10_05_Plymouth.png) |
| O'Brien | +111.2%\* | [View](https://github.com/mbenson8989/Iowa-Election-Analysis/blob/main/graphics/IA_top10_06_OBrien.png) | [Download](https://raw.githubusercontent.com/mbenson8989/Iowa-Election-Analysis/main/graphics/IA_top10_06_OBrien.png) |
| Wayne | +108.1%\* | [View](https://github.com/mbenson8989/Iowa-Election-Analysis/blob/main/graphics/IA_top10_07_Wayne.png) | [Download](https://raw.githubusercontent.com/mbenson8989/Iowa-Election-Analysis/main/graphics/IA_top10_07_Wayne.png) |
| Sac | +108.0%\* | [View](https://github.com/mbenson8989/Iowa-Election-Analysis/blob/main/graphics/IA_top10_08_Sac.png) | [Download](https://raw.githubusercontent.com/mbenson8989/Iowa-Election-Analysis/main/graphics/IA_top10_08_Sac.png) |
| Lyon | +103.6%\* | [View](https://github.com/mbenson8989/Iowa-Election-Analysis/blob/main/graphics/IA_top10_09_Lyon.png) | [Download](https://raw.githubusercontent.com/mbenson8989/Iowa-Election-Analysis/main/graphics/IA_top10_09_Lyon.png) |
| Carroll | +102.8%\* | [View](https://github.com/mbenson8989/Iowa-Election-Analysis/blob/main/graphics/IA_top10_10_Carroll.png) | [Download](https://raw.githubusercontent.com/mbenson8989/Iowa-Election-Analysis/main/graphics/IA_top10_10_Carroll.png) |

</details>

## The Guarantee Clause

**Draft X post, not posted (263 characters; X's limit is 280):**

> Did you know? It's NOT your job to prove our elections are free and fair. The Guarantee Clause puts that on the government. EO 14399 (Mar. 31, 2026, 91 FR 17125) cites it and calls enforcing federal law an "unavoidable duty." Iowa, the burden is on them, not you.

<details>
<summary>Guarantee Clause graphics</summary>

[![The Guarantee Clause, Iowa](https://raw.githubusercontent.com/mbenson8989/Iowa-Election-Analysis/main/graphics/IA_guarantee_clause.png)](https://raw.githubusercontent.com/mbenson8989/Iowa-Election-Analysis/main/graphics/IA_guarantee_clause.png)

| Graphic | View on GitHub | Download |
|---|---|---|
| Portrait graphic | [View](https://github.com/mbenson8989/Iowa-Election-Analysis/blob/main/graphics/IA_guarantee_clause.png) | [Download](https://raw.githubusercontent.com/mbenson8989/Iowa-Election-Analysis/main/graphics/IA_guarantee_clause.png) |
| X card (landscape) | [View](https://github.com/mbenson8989/Iowa-Election-Analysis/blob/main/graphics/IA_guarantee_clause_xcard.png) | [Download](https://raw.githubusercontent.com/mbenson8989/Iowa-Election-Analysis/main/graphics/IA_guarantee_clause_xcard.png) |

</details>

**Sources**

- U.S. Constitution, Article IV, Section 4: "The United States shall guarantee to every State in this Union a Republican Form of Government, and shall protect each of them against Invasion; and on Application of the Legislature, or of the Executive (when the Legislature cannot be convened) against domestic Violence."
- [Executive Order 14399, "Ensuring Citizenship Verification and Integrity in Federal Elections"](https://www.federalregister.gov/documents/2026/04/03/2026-06601/ensuring-citizenship-verification-and-integrity-in-federal-elections), signed March 31, 2026, published April 3, 2026 at 91 FR 17125 (also on [whitehouse.gov](https://www.whitehouse.gov/presidential-actions/2026/03/ensuring-citizenship-verification-and-integrity-in-federal-elections/)). Its opening cites "the Federal Government's constitutional obligation to guarantee a republican form of Government to every State in the Union, U.S. Const. Art. IV, Sec. 4." Section 1 says: "The Federal Government has an unavoidable duty under Article II of the Constitution of the United States to enforce Federal law, which includes preventing violations of Federal criminal law and maintaining public confidence in election outcomes."

<details>
<summary>Analysis and wiki charts</summary>

These are the charts already shown on the [Graphs](Graphs), [Floor and Ceiling Counties](Floor-and-Ceiling), and [Bottom-Up Reverse Math](Reverse-Math) pages. They now live in the same [`graphics/`](https://github.com/mbenson8989/Iowa-Election-Analysis/tree/main/graphics) folder.

| Chart | Used on | View on GitHub | Download |
|---|---|---|---|
| County slope chart, G 2022 to G 2026\* | [Graphs](Graphs), [Floor and Ceiling](Floor-and-Ceiling) | [View](https://github.com/mbenson8989/Iowa-Election-Analysis/blob/main/graphics/IA_Slope_G2022_to_G2026.png) | [Download](https://raw.githubusercontent.com/mbenson8989/Iowa-Election-Analysis/main/graphics/IA_Slope_G2022_to_G2026.png) |
| ΔG by population | [Graphs](Graphs), [Floor and Ceiling](Floor-and-Ceiling) | [View](https://github.com/mbenson8989/Iowa-Election-Analysis/blob/main/graphics/IA_DeltaG_by_Population.png) | [Download](https://raw.githubusercontent.com/mbenson8989/Iowa-Election-Analysis/main/graphics/IA_DeltaG_by_Population.png) |
| Stacked share bars, by population | [Graphs](Graphs) | [View](https://github.com/mbenson8989/Iowa-Election-Analysis/blob/main/graphics/IA_Stacked_Share_Reg_Loss_by_Population.png) | [Download](https://raw.githubusercontent.com/mbenson8989/Iowa-Election-Analysis/main/graphics/IA_Stacked_Share_Reg_Loss_by_Population.png) |
| Stacked share bars, by 2022 Democratic share | [Graphs](Graphs) | [View](https://github.com/mbenson8989/Iowa-Election-Analysis/blob/main/graphics/IA_Stacked_Share_Reg_Loss_by_2022_Dem_Share.png) | [Download](https://raw.githubusercontent.com/mbenson8989/Iowa-Election-Analysis/main/graphics/IA_Stacked_Share_Reg_Loss_by_2022_Dem_Share.png) |
| Paired bars, Democratic share of ballots 2022 vs 2026\* | [Graphs](Graphs) | [View](https://github.com/mbenson8989/Iowa-Election-Analysis/blob/main/graphics/IA_Paired_Bars_Dem_Share_2022_2026.png) | [Download](https://raw.githubusercontent.com/mbenson8989/Iowa-Election-Analysis/main/graphics/IA_Paired_Bars_Dem_Share_2022_2026.png) |
| Residual bars by population | [Graphs](Graphs), [Reverse Math](Reverse-Math) | [View](https://github.com/mbenson8989/Iowa-Election-Analysis/blob/main/graphics/IA_Residual_Bars_by_Population.png) | [Download](https://raw.githubusercontent.com/mbenson8989/Iowa-Election-Analysis/main/graphics/IA_Residual_Bars_by_Population.png) |
| Residual strip, 2022–2026\* vs 2018–2022 control | [Graphs](Graphs) | [View](https://github.com/mbenson8989/Iowa-Election-Analysis/blob/main/graphics/IA_Residual_Strip_2022_2026_vs_2018_2022_Control.png) | [Download](https://raw.githubusercontent.com/mbenson8989/Iowa-Election-Analysis/main/graphics/IA_Residual_Strip_2022_2026_vs_2018_2022_Control.png) |
| ΔG versus population scatter | [Graphs](Graphs) | [View](https://github.com/mbenson8989/Iowa-Election-Analysis/blob/main/graphics/IA_DeltaG_vs_Population_Scatter.png) | [Download](https://raw.githubusercontent.com/mbenson8989/Iowa-Election-Analysis/main/graphics/IA_DeltaG_vs_Population_Scatter.png) |

</details>

---
**Related:** [Home](Home) · [Bottom-Up Reverse Math](Reverse-Math) · [Locked Iowa Formula](Locked-Iowa-Formula) · [Floor and Ceiling Counties](Floor-and-Ceiling) · [Graphs](Graphs)
