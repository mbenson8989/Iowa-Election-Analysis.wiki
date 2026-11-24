# Start Here: README

_New to this? This page explains, in plain language, what this wiki is, where the numbers come from, and how to read them._

> **This is a hypothesis, not a finding.** The numbers here show a pattern. They do not prove fraud, intent or cause. Figures marked \* are from 2026 and are unofficial until the Iowa Secretary of State finishes the State Canvass.

## What this is

This wiki looks at Iowa's governor races in 2022 and 2026, county by county, for all 99 counties. It asks one simple question: **did each county's Democratic vote move the way its Democratic registration would lead you to expect?**

## Where the numbers come from

Every number on this wiki was pulled directly from the **Iowa Secretary of State's official sources**. Nothing comes from news outlets or third-party data:

- **2022 votes:** the official [2022 State Canvass summary](https://sos.iowa.gov/elections/pdf/2022/general/govcanvsummary.pdf)
- **2022 ballots cast:** the official [2022 turnout report](https://sos.iowa.gov/elections/pdf/2022/general/turnout.pdf)
- **Voter registration:** the Secretary of State's county registration reports for November 1 of each year, counting both active and inactive voters
- **2026 votes and ballots:** the Secretary of State's [Election Night Results site](https://electionresults.iowa.gov/), version 387276 (Nov 19, 2026). These are **unofficial** until the State Canvass is done, and Van Buren County had not certified when the data was pulled.

## See the data yourself

You don't have to take our word for any of it. The [Iowa County PDF Information](Iowa-County-PDF-Information) page in the sidebar links to a PDF covering all 99 counties. For each county it shows Democratic registration, Democratic votes and total ballots for both years, plus how much each one changed. Every one of its 1,400 cells was checked against the raw Secretary of State files before it was posted.

## What "reverse-factoring" means, in plain terms

For each county, take two percentages:

1. **Vote share:** what percent of all ballots went to the Democratic candidate for governor.
2. **Registration share:** what percent of registered voters are registered Democrats.

The difference between the two (vote share minus registration share) is called **G**. It's a rough measure of how far a county's Democratic vote ran ahead of, or behind, its Democratic registration.

Next, compare G in 2026 with G in 2022. That change is called **ΔG** ("delta G"). Democratic registration fell in 98 of Iowa's 99 counties between 2022 and 2026, so you might expect the Democratic vote share to slip too. The method subtracts that expected drop and then works **backward** to estimate how many votes are left unexplained. That backward step is the "reverse" in reverse-factoring.

**A real example, Polk County (rounded):**

- 2022: Democrats were 41.3% of registered voters, and the Democratic candidate got 52.2% of ballots. That makes G about +10.9.
- 2026\*: Democrats were 38.6% of registered voters, and the Democratic candidate got 66.0%\* of ballots. That makes G about +27.3\*.
- ΔG is about +16.4\* points. Registration share fell 2.7 points, so after subtracting that, about +13.8\* points (roughly 31,000\* votes) are left unexplained.

## What the Iowa numbers show

- ΔG went up in **all 99 counties**. The middle (median) county rose about **+19.4\* points**.
- Morissa's surplus equation has the form **S = m × (D/100) + b**, where D is the Democratic registration share in percent, m is the multiplier and b is the offset. Each state fits its own m and b from its own counties. Iowa's locked values are still under review and will be posted on [Locked Iowa Formula](Locked-Iowa-Formula) once Morissa approves them.
- **An important caution:** the same test run on 2018→2022, when both years are official, gives a spread across counties that is just as tight, with the shift going the other direction. An even, statewide shift can also come from an ordinary political swing. That's one reason this stays a hypothesis.

## How Morissa developed the method

Morissa Benson (CD3 Vice Chair, Nebraska GOP) first built this method on Nebraska's 93 counties. Since then, the same steps have been applied state by state. Each state fits its own numbers from its own official data, so nothing from Nebraska is carried into Iowa's figures.

## The bigger picture

Election manipulation, if it exists, would almost certainly be **multifaceted**: several methods working together, not one single trick. This analysis is **one lens** on that question. It flags where the numbers look unusual; it can't say why.

For the story behind the numbers, read Morissa's own write-up on her [Substack](https://moebenson.substack.com/), starting with [The Back Room](https://moebenson.substack.com/p/the-back-room) (Nov 13, 2026). There she writes: "I understand that this is a hypothesis. This is me lining up facts to come to a conclusion that hasn't been determined yet." In [Who Holds The Keys](https://moebenson.substack.com/p/who-holds-the-keys) (Nov 18, 2026), she writes: "I'm not saying anyone has used it that way." More of her posts are listed under [Morissa Benson on Substack](Resources#morissa-benson-on-substack) on the Resources page.

## Where to go next

- [Home](Home): overview and key results
- [Floor and Ceiling Counties](Floor-and-Ceiling): the counties at each extreme
- [Bottom-Up Reverse Math](Reverse-Math): the backward calculation, step by step
- [Graphs](Graphs): charts for all 99 counties
- [Iowa County PDF Information](Iowa-County-PDF-Information): the downloadable data
- [Locked Iowa Formula](Locked-Iowa-Formula): the equation and a blank worksheet to check any county yourself
- [Resources](Resources): the Attorney General letter, the 99 county auditor letters, data sources, voting equipment, laws, and graphics
