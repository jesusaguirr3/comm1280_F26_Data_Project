# References

Every source behind this project, in APA 7th edition, alphabetical by author. The note under each entry says where we used it.

[Back to the project overview](README.md)

---

**Casey, W., & Jacobs, J. (1971).** *Summer nights* [Song]. In *Grease*.

The melody our song borrows. The words in [December Nights](data_story/december_nights_song.md) are our own.

**City of Philadelphia. (n.d.-a).** *Development impact tax.* https://www.phila.gov/services/payments-assistance-taxes/taxes/business-taxes/business-taxes-by-type/development-impact-tax/

The 1% tax on residential construction cost that took effect alongside the abatement cut.

**City of Philadelphia. (n.d.-b).** *Real estate tax.* https://www.phila.gov/services/payments-assistance-taxes/taxes/property-and-real-estate-taxes/real-estate-tax/

The 1.3998% property tax rate, which is what makes it possible to say what an abatement was worth in dollars.

**Department of Licenses and Inspections. (2026).** *Licenses and inspections building and zoning permits* [Data set]. OpenDataPhilly. https://opendataphilly.org/datasets/licenses-and-inspections-building-and-zoning-permits/

The core data set. Every permit count in the project comes from here, collected through the city’s public SQL endpoint in [notebook 01](data_analysis/01_collect_permit_data.ipynb).

**Freddie Mac. (2025).** *Primary mortgage market survey* [Data set]. https://www.freddiemac.com/pmms

Annual average 30-year fixed mortgage rates, used for context in [notebook 05](data_analysis/05_finding_a_comparison_group.ipynb) and to show what the rate rise did to a buyer in the [data story](data_story/data_story.md).

**Internal Revenue Service. (2023).** *SOI tax stats: Individual income tax statistics, 2021 ZIP code data* [Data set]. https://www.irs.gov/statistics/soi-tax-stats-individual-income-tax-statistics-2021-zip-code-data-soi

Average income per tax return by ZIP code, used in [notebook 04](data_analysis/04_assessments_and_neighborhoods.ipynb) to sort neighborhoods by income. We came to it after the Census Bureau put its American Community Survey endpoint behind an API key.

**Office of Property Assessment. (2024).** *Application for the exemption of real estate taxes due to improvements: Rehab construction for residential properties* [Form]. City of Philadelphia.

The form that settles which abatements Council actually cut. It lists `Ord. 961` for a renovation and `DECLINING Ord. 1456-A` for new construction, which is the evidence behind our second comparison group.

**Office of Property Assessment. (2026).** *Philadelphia properties and assessment history* [Data set]. OpenDataPhilly. https://opendataphilly.org/datasets/philadelphia-properties-and-assessment-history/

Market values, the exempt building value that records the abatement itself, and whether a parcel is still vacant land. Used throughout [notebook 04](data_analysis/04_assessments_and_neighborhoods.ipynb).

**Philadelphia City Council. (2019).** *Bill no. 190944-A: Real estate tax abatement for new residential construction.* https://files.amlegal.com/pdffiles/Philadelphia/190944-A.pdf

The bill that cut the residential abatement, originally with a 31 December 2020 deadline.

**Philadelphia City Council. (2020a).** *Bill no. 200366: Deadline for the residential new-construction tax abatement.* https://city-council.org/files/200366

The extension, passed on 10 December 2020, which moved the deadline to 31 December 2021 and gave us two deadlines to compare.

**Philadelphia City Council. (2020b).** *Bill no. 200653: Real estate tax abatements for industrial and commercial properties.* https://city-council.org/files/200653

The commercial abatement cut, from 100% to 90%, which is part of why commercial construction could not serve as our comparison group.

**Philadelphia City Council. (2020c).** *Bill no. 200556: Development impact tax.* https://city-council.org/files/200556

The impact tax as enacted.

**Philadelphia Water Department. (2021, December 16).** *Utility plan review deferral for tax abatement.* Development Services. https://water.phila.gov/development/

Guidance confirming that what mattered was holding an issued building permit by the deadline, not merely having applied. This is why we count issued permits.

**U.S. Census Bureau. (2025).** *Building permits survey: County monthly data* [Data set]. https://www2.census.gov/econ/bps/County/

Monthly single family building counts for Philadelphia and the four counties beside it. This is the comparison group, collected in [notebook 05](data_analysis/05_finding_a_comparison_group.ipynb). The survey marks which months a county actually filed, which matters because Philadelphia did not file for sixteen months of our window.
