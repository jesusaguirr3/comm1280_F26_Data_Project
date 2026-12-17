# What happens when a tax break ends?

Philadelphia’s ten-year abatement and the December 2021 deadline.

COMM 1280, Data Science for Communication, Fall 2026. Jesus Aguirre and Lisandro Collazo.

## The question

For nearly twenty years, Philadelphia offered developers a generous deal: build a home and pay no property tax on the new building for ten years. City Council eventually reduced the abatement and introduced a 1% tax on residential construction. Both changes took effect on January 1, 2022, giving developers until December 31, 2021, to secure their building permits under the old deal.

We wanted to see how developers responded. Did they race against the clock to secure their permits, and did construction activity return to normal once the deadline passed?

## What we found

Between January and October 2021, Philadelphia issued an average of 98 permits a month for new residential construction, across about 85 separate addresses. December 2021 brought 642 permits at 385 addresses, and January 2022 brought 36.

We count projects as well as permits because a single development files one permit per house. One project in Fishtown, 2001 Beach Street, accounts for 134 of December’s 642 permits on its own. Counted as projects, the rush is 4.55 times a normal month rather than 6.54.

Developers pulled roughly 388 projects forward. The city then issued about 1,722 fewer than its old pace would suggest over the following three years, so the rush accounts for less than a quarter of the shortfall. Building did not move. Most of it did not happen.

**About four fifths of that decline cannot be explained by interest rates or anything else that happened to the wider housing market.** We can now say that because we found a comparison group, which is the main thing that changed since our initial presentation.

The comparison group is the suburbs. The ten year abatement is a City of Philadelphia programme, so Bucks, Chester, Delaware and Montgomery counties never had it and nothing changed for them on 1 January 2022. They borrow at the same rates and hire the same trades. None of the four rushed the deadline, and all four are still near their old pace while Philadelphia sits at 44% of its.

Four fifths is better read as a ceiling than a floor, because the suburbs have more land and a different mix of buyers. What makes it worth quoting is that a second and completely separate comparison, renovations inside the city, gives roughly the same answer.

## Three discoveries that shaped our project

**The records told a misleading story.** Our initial analysis showed new construction permits climbing from 326 in 2016 to 10,281 in 2019. A thirtyfold increase certainly caught our attention, especially since the city consistently issued between 44,000 and 64,000 total permits each year during that period. Philadelphia had switched permit records systems, and the older records classified construction differently. We traced the transition to March 2020 and began our analysis in April 2020. Notebook 02 walks through this discovery.

**Our first comparison group fell apart, for a reason we had wrong.** We originally planned to compare residential construction with commercial construction. A separate ordinance did reduce the commercial abatement on the same date, which is the explanation we gave in November. The larger reason turned out to be different: 71% of Philadelphia’s "commercial" new building permits sit on residential or mixed-use parcels, because the city permits an apartment building under the commercial building code. Most of our control group was the treatment group with a different label on it.

**The comparison group is the suburbs, and a second one was inside our data all along.** The abatement is a city programme, so the four suburban counties are untreated by construction. They did not rush December 2021 at all, 0.96 times a normal month against Philadelphia’s 4.55, and they held at 90% of their old pace where Philadelphia fell to 44%.

Inside the city, Council cut the abatement for building a new home and left the abatement for improving an existing one untouched, which the city’s own application form confirms by marking the new-construction ordinance "declining" and leaving Ordinance 961 unmarked. Renovations fell only to 85%. Two unrelated comparisons, two different agencies, the same answer. Notebook 05 works both through.

## Getting around the repository

- `data/` contains the original downloads and cleaned monthly permit counts.
- `data_analysis/` contains five notebooks, numbered in the order they should run. Notebooks 01, 04 and 05 download everything they need, so the analysis reproduces from a fresh clone.
- `data_story/` contains our written piece for a general audience, plus a song: new words to “Summer Nights” sung by the two of us, with every figure in the lyrics traced back to the notebook it came from.
- `presentations/` contains our presentation slides, as PowerPoint files and PDFs.

All five notebooks are complete and consistent with each other. Notebook 03 reports every headline figure both ways, counting permits and counting separate addresses, and notebooks 04 and 05 carry the address count through.

## Where the data comes from

We collected building permits and property assessments from the City of Philadelphia through OpenDataPhilly, using the city’s public SQL endpoint.

Neighborhood income comes from the Internal Revenue Service’s Statistics of Income, by ZIP code. We had planned to use the American Community Survey, and we changed sources during the project. The Census Bureau now requires an API key for that endpoint, and a request without one returns a web page reading "Missing Key" together with a success code, so it fails silently rather than loudly. We did not want the analysis to depend on a key a reader does not have. Notebook 04 explains the trade, including the fact that a ZIP code is a blunter unit than a census tract.

We reviewed Philadelphia City Council bills 190944-A, 200366, 200556 and 200653, and the Office of Property Assessment’s rehab abatement application, to establish which permits each policy actually touched. Guidance from the Philadelphia Water Department, published in December 2021, clarified the requirement to secure an issued building permit by the deadline.

Full APA citations appear on the references slide of our presentations.
