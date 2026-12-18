# AI Usage Disclosure

**Primary tool:** Claude (Anthropic), accessed through Claude Code.

**Why we used it:** Neither of us had experience working with a public SQL API in Python, and the project required more data engineering than we initially anticipated. We used Claude within the scope of the course’s AI policy to overcome technical challenges, assist with research, and provide a second perspective on our analysis.

## 1. Data collection

We used Claude to help retrieve Philadelphia’s building permit records through the city’s Carto SQL endpoint. It also helped us batch property assessment requests when the endpoint rejected queries containing thousands of parcel numbers and process the 219 MB national IRS dataset in chunks.

Specifically, Claude generated the SQL queries in Notebook 01, the `get_parcels` batching function in Notebook 04, and the chunked IRS data reader in the same notebook.

We ran the code ourselves, checked the returned record counts against the city’s published figures, and retained the code after reviewing the results.

## 2. Statistical analysis

We used Claude to translate our research questions and proposed statistical methods into Python code. This included calculating monthly permit and address counts, conducting the "moved or lost" analysis, implementing a difference-in-differences comparison with Philadelphia’s suburbs, running a placebo test, performing bootstrap resampling, and checking pre-trends using standard errors.

We determined what each comparison was intended to measure and which time periods to examine. Claude helped implement those decisions in code. Before relying on the results, we manually verified the calculations behind our main findings.

## 3. Research and data quality

This was arguably the most valuable part of using Claude. Early in the project, our permit counts looked unusually low. We asked Claude to help investigate, and it identified a change in Philadelphia’s permit recording system in March 2020 that explained a thirtyfold increase in recorded permits. As a result, we moved our analysis start date to April 2020, a decision that substantially changed the direction of the project.

Claude also helped identify several other data quality issues:

- The Census ACS endpoint was failing silently without an API key.
- The permit and property assessment datasets used different census tract identifier formats.
- The Census county-level column we initially selected represented single-family buildings rather than all residential construction.
- Philadelphia had sixteen months of missing Census building permit returns within our study period.

It also identified a methodological problem with using a parcel’s current market value to estimate the potential benefit of the tax abatement. Because a property’s present value can depend on whether construction ultimately occurred, using it would introduce circular reasoning into the analysis.

## 4. Brainstorming, critical feedback, and quality control

Beyond the technical and research aspects of the project, we used AI as a second pair of eyes throughout the entire process.

When considering different research angles, potential explanations, or additional avenues of investigation, we consulted AI to get another perspective. We used it as a sounding board to challenge our assumptions, explore alternative interpretations, and identify questions we might otherwise have overlooked.

We also asked AI to review our research and writing for inconsistencies, contradictions, gaps in reasoning, and conclusions that might not be fully supported by our evidence. This helped us strengthen our arguments and maintain consistency between our analysis and the final article.

Overall, AI was an ongoing collaborative tool throughout the project. It helped us think through ideas, question our assumptions, overcome technical challenges, and help communicate our findings more effectively.
