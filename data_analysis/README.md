# Data analysis

[Back to the project overview](../README.md)

Five notebooks. They run in order, and they need pandas, numpy, matplotlib and requests, and nothing else. The ones that need data download it themselves, so the whole analysis reproduces from a fresh clone.

## [01. Collecting the permit records](01_collect_permit_data.ipynb)

Pulls Philadelphia’s permit records from the city’s public endpoint and saves them to `data/raw/`. It also sets the filter the rest of the project depends on. One construction project files several permits, so we keep only building permits and leave out the separate electrical, plumbing and sprinkler ones.

This notebook carries a correction. We first justified that filter by saying remodels never qualified for the tax break. That is wrong. Remodels have their own abatement, which Council did not cut, and realising it is what gave us the comparison group later. The filter was still right. The reason we gave for it was not.

## [02. Checking what the records can show](02_data_quality_and_coverage.ipynb)

At first glance the city appeared to go from almost no building to a huge boom between 2016 and 2019, while its total permit count barely moved. It had changed permit systems, and the older records label construction differently.

This is the notebook that changed the project. Taking those early numbers at face value would have produced a dramatic finding that was entirely an artifact. It sets April 2020 as the earliest month we can trust.

## [03. The deadline effect](03_the_deadline_effect.ipynb)

The main analysis. It counts permits by month, measures the December 2021 rush, and asks whether developers moved projects forward or whether building fell for good.

It reports every headline figure two ways, once counting permits and once counting separate addresses, because a single development files one permit per house.

## [04. Which neighborhoods rushed hardest](04_assessments_and_neighborhoods.ipynb)

Asks whether the rush was bigger where the tax break was worth more. It joins permits to the city’s property assessments, sorts neighborhoods by home value and by income, and compares the rush and the aftermath in each half of the city.

It also answers a question notebook 03 could only raise: how many of those December sites were ever built on at all.

## [05. Philadelphia against its suburbs](05_finding_a_comparison_group.ipynb)

The notebook that solves the project’s biggest problem, which is telling the tax change apart from interest rates.

The abatement is a City of Philadelphia program, so the four counties beside it never had one. They faced the same economy without the same policy. Philadelphia fell to 44% of its old pace and they fell to 90% of theirs.

It then asks the same question a second way without leaving the city, because Council kept the abatement for improving an existing home. Renovations fell only to 85%, which gives roughly the same answer from a different direction. It also runs a placebo on a year with no deadline, bootstraps the estimate, and shows that builders raced this deadline twice, because the first version was called off three weeks before it would have landed.

## How we worked

Notebook files are painful to merge, so each notebook has one owner and only that person edits it. Where a later notebook changes an earlier one’s figure, we say so in the later notebook rather than quietly editing the earlier one.
