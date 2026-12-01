# Thread & Trace: From supplier lists to safer workplaces

A supplier risk and transparency dashboard for five fashion companies (Zalando, H&M, Otto Group, ABOUT YOU, ARMEDANGELS). It shows where factories are, how much workplace safety information is visible, and which suppliers to look at first.

**Live dashboard (Power BI):** https://app.powerbi.com/view?r=eyJrIjoiZDUzNWNjYjctZDJmOS00Mjc1LTljNGEtMzQ2MWYxNmU1ZDc1IiwidCI6ImU3YmJhNmZkLTc0Y2ItNDI1Ni1iOTYyLWJmNmU0NzEzZTExMCJ9
**PDF version:** [Thread & trace dashboard (PDF)](Thread%20%26%20trace%20nn.pdf)

![Where to focus next: the priority groups](05-where-to-focus.png)
## The business question
Which supplier factories should a fashion company check first for workers' rights and safety, and where is the information too thin to tell?

## What I found
- **94 large factories** (about 223,000 estimated workers) are in higher-risk countries (ITUC 5/5+), employ over 1,000 workers and show no safeguards in the public data yet. 89 of them are on H&M's list. This is the best place to start conversations with suppliers.
- A further **396 factories** (about 1.16 million estimated workers) are in higher-risk countries but already show at least one safeguard. Here the work is to build on what is there.
- For **658 factories** (17% of the 3,856 in clothing) there is no worker estimate yet, mostly on the Otto Group and ABOUT YOU lists. The first step there is to complete the data.
- A factory with no safety information is not necessarily unsafe. It means the information is not visible. I therefore do not give factories a "score". I combine country risk with the safeguards that can be seen, and I treat missing data as a finding in itself.

## How I did it (in plain words)
1. **Data:** factory lists for five companies from Open Supply Hub (4,310 factory listings in 61 countries; 3,856 factories in the clothing supply chain), loaded into Google BigQuery.
2. **Cleaning:** worker numbers arrive as ranges from several contributors. For each range I took the midpoint, then the median per factory, and ignored values under 10.
3. **Joining:** I added the ITUC Global Rights Index 2026 as country-level labour-rights risk.
4. **Grouping:** each factory goes into one of four priority groups: A Focus first, B Build on what's there, C Complete the data, D Keep monitoring.
5. **Dashboard:** a multi-page, interactive Power BI report with an About page that explains sources and limits.

## Limits
- The data is voluntary and incomplete. Missing information does not mean missing protection.
- The map only shows factories with usable locations.
- Worker numbers are estimates built from ranges.
- This is an independent portfolio project, not an audit and not a statement about any company's practices.

## Tools
SQL (Google BigQuery), Power BI, DAX

## Sources
- [Open Supply Hub](https://opensupplyhub.org): factory lists
- [ITUC Global Rights Index 2026](https://www.ituc-csi.org/ituc-global-rights-index): country labour-rights ratings

The data belongs to its owners. Please get it from the original sources.

## Kurzfassung (Deutsch)
Dieses Projekt wertet die Lieferantenlisten von Zalando, H&M, Otto Group, ABOUT YOU und ARMEDANGELS aus Open Supply Hub aus und verbindet sie mit dem ITUC Global Rights Index 2026. Das Dashboard zeigt, welche Fabriken zuerst geprüft werden sollten und wo die Datenlage zu dünn ist. Fehlende Angaben bedeuten nicht fehlenden Schutz, deshalb gibt es keine Einzelbewertung, sondern eine Priorisierung nach Länderrisiko und sichtbaren Schutzmaßnahmen.

## Author
Vanessa Chekwube Ani · Munich · [GitHub](https://github.com/miss-nessa6)
