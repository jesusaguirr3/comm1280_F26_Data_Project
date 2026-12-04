# Data analysis

This folder contains five notebooks that run in numerical order. They need pandas, numpy, matplotlib and requests, and nothing else. Notebooks 01, 04 and 05 download the data they use, so anyone can reproduce the analysis from a fresh clone.

## The notebooks

**`01_collect_permit_data.ipynb`**

This notebook retrieves Philadelphia's permit records from the city's public SQL endpoint and saves them to `data/raw/`. It also explains how we filter the data. Since individual construction projects often generate several permits, we exclude separate electrical, plumbing and sprinkler permits to avoid counting the same project multiple times.

This notebook carries a correction. We originally justified keeping only New Construction by saying that "remodels never qualified for the tax break." That is wrong: remodels have their own abatement, which Council did not cut, and realising it is what gave us the comparison group in notebook 05. The filter itself is still right, so we kept the filter, corrected the reason in place, and said where the correction came from.

**`02_data_quality_and_coverage.ipynb`**

This notebook examines the reliability of the older permit records. At first glance, Philadelphia appeared to experience an extraordinary construction boom between 2016 and 2019, with new construction permits increasing more than thirtyfold while overall permit activity remained relatively stable.

Digging into the records revealed that Philadelphia had changed its permit systems. This discovery changed the course of our project. Had we taken the original numbers at face value, we would have reported a dramatic policy effect that largely reflected a change in recordkeeping. The notebook establishes April 2020 as the earliest reliable starting point.

**`03_the_deadline_effect.ipynb`**

Our main descriptive analysis. It organizes permits by month, measures the December 2021 surge, and asks whether developers simply moved future projects forward or whether permitting fell in a more lasting way. It also explains why commercial construction did not work as a comparison group.

It now reports every headline figure two ways, once counting permits and once counting separate addresses, because a single development files one permit per house. The rush is 6.5 times a normal month on permits and 4.5 on addresses, and the shortfall is 2.5 times the rush on permits and 4.4 on addresses. Notebook 05 explains why the correction makes the conclusion stronger rather than weaker, and adds a third, stricter way of counting.

**`04_assessments_and_neighborhoods.ipynb`**

This notebook asks whether the rush was bigger where the tax break was worth more. It joins permits to the city's property assessments on the OPA account number, sorts neighborhoods by home value and by income, and compares the rush and the aftermath in each half of the city.

It also answers a question notebook 03 could only raise. Using today's assessment category, it measures how many December 2021 sites were ever built on at all.

**`05_finding_a_comparison_group.ipynb`**

The notebook that addresses our biggest problem. The ten year abatement is a City of Philadelphia programme, so the four suburban counties never had it and make a comparison group that faced the same economy without the same tax change. Philadelphia fell to 44% of its old pace and they fell to 90% of theirs, which leaves about four fifths of Philadelphia's fall unexplained by the housing market.

It then checks the same question a second way without leaving the city, because Council cut the abatement for building a new home and left the abatement for improving an existing one alone. Renovations fell only to 85%, which gives roughly the same answer from a different direction.

It also corrects the project's counting, shows that an ordinary Philadelphia December is not busy, and documents the fact that builders raced this deadline twice, because the original version expired on 31 December 2020 and Council extended it on 10 December 2020.

## The numbers

Notebook 03, counting permits:

| Measure | Permit count |
|---|---:|
| Monthly average, January to October 2021 | 98 |
| November 2021 | 218 |
| December 2021 | 642 |
| January 2022 | 36 |
| Annual pace before the deadline | About 1,177 |
| Annual pace, 2022 to 2024 | About 628 |
| Estimated permits pulled forward during the rush | About 664 |
| Cumulative shortfall relative to the old pace | About 1,649 |

Notebook 05, counting separate addresses:

| Measure | Project count |
|---|---:|
| Monthly average, January to October 2021 | 85 |
| December 2021 | 385 |
| The rush, against a normal month | 4.55 times |
| Annual pace before the deadline | About 1,016 |
| Estimated projects pulled forward | About 388 |
| Cumulative shortfall relative to the old pace | About 1,722 |
| Shortfall as a multiple of the rush | 4.44 |

Notebook 05, the comparison:

| Group | December 2021 rush, projects | Level 2022 to 2024 |
|---|---:|---:|
| New home | 4.55 times normal | 53% of the old pace |
| New apartment or commercial | 5.43 times normal | 45% |
| Altering a home | 1.08 times normal | 85% |
| Altering a commercial building | 1.26 times normal | 96% |

Notebook 05, the comparison that matters:

| | A normal month in 2021 | December 2021 | 2022 to 2024 |
|---|---:|---:|---:|
| Philadelphia | 85 projects | 385, or 4.55 times normal | 44% of its old pace |
| Bucks, Chester, Delaware, Montgomery | 320 buildings | 307, or 0.96 times normal | 90% of their old pace |

Philadelphia fell 56 points and the suburbs explain 10 of them, so about 82% of the fall is Philadelphia specific. The same calculation on a year with no deadline returns 13%. The second comparison, renovations inside the city, puts it at roughly 70%.

We count separate addresses throughout rather than permits, because one development files one permit per house. Notebook 05 shows what the other two defensible ways of counting would give and why we settled on this one.

## How we split the work

We divide the notebooks between ourselves to avoid stepping on each other's toes. Since `.ipynb` files can be difficult to merge, each notebook has one owner and only that person edits it.

We pull the latest changes before starting work, push our changes when we finish and keep each other informed so that neither of us works from an outdated version of the repository.

Because notebooks 03, 04 and 05 are owned by different people, corrections to an earlier notebook are written up in the later one rather than edited in directly. Each notebook says plainly where a later one restates its figures.
