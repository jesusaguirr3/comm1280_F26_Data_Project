# Data

Every file in this folder is downloaded by a notebook. We have not manually entered or edited any of the records. Notebook 01 collects the permit files, notebook 04 collects the property and income files, and notebook 05 collects the alteration permits. Each download skips itself if the file is already on disk, so re-running a notebook does not re-fetch what you already have.

## raw/

### Collected by notebook 01

**`new_construction_building_permits_2016_2024.csv`** contains 9,486 rows, each a new construction building permit that Philadelphia issued between 2016 and 2024. It includes residential and commercial building permits only, and it is the foundation of our analysis.

**`all_permits_by_year_2016_2024.csv`** contains nine rows comparing the total number of permits the city issued each year with the number classified as new construction. Notebook 02 uses this file to distinguish changes in construction activity from changes in recordkeeping.

**`permit_record_system_by_month_2016_2024.csv`** groups monthly permits by the computer system that recorded them. This file helped us pinpoint when Philadelphia completed its transition between permit systems.

### Collected by notebook 04

**`property_assessments.csv`** contains 4,586 rows, one for each parcel that appears on a residential new construction permit and that the Office of Property Assessment recognises. It carries market value, the taxable and exempt portions of the building and land, the property category and the year built. The exempt building value is the abatement itself, which is how we can tell which parcels actually received the tax break.

**`tract_median_home_value.csv`** contains 320 rows, one per census tract, with the number of residential parcels in the tract and the median market value among them. We use it to sort neighborhoods by how expensive they are, using a figure that no single builder's decision could move.

**`irs_income_by_zip_2021.csv`** contains 201 rows, one per Pennsylvania ZIP code beginning 19, with the number of tax returns filed, total adjusted gross income and the average income per return. Only 43 of these ZIP codes appear in Philadelphia permits; the rest are suburbs and never match.

### Collected by notebook 05

**`census_building_permits_by_county_2020_2024.csv`** contains 300 rows, one per county per month from January 2020 to December 2024, covering Philadelphia and the four Pennsylvania counties that border it. It records how many residential buildings each county permitted, and separately how many of those the county actually reported rather than the Census Bureau estimating. That second column matters: Philadelphia did not file from June to November 2021, so we use the city's own records for Philadelphia and these figures only for the suburbs. It comes from the Census Bureau's Building Permits Survey.

**`alteration_building_permits_2020_2024.csv`** contains 25,855 rows covering April 2020 to December 2024, each one a building permit to add to or alter an existing structure. 16,216 are residential and 9,639 are commercial. These are our comparison group, because Council cut the abatement for new construction and left the abatement for improving an existing home alone.

All permit and assessment files come from the City of Philadelphia, through OpenDataPhilly, from the public SQL endpoint at https://phl.carto.com/api/v2/sql. The permit files were downloaded on November 24, 2026 and the remainder on December 3, 2026. The income file comes from the Internal Revenue Service's Statistics of Income, 2021 ZIP code data.

## Why we only count building permits

A single house can generate a small mountain of paperwork. In addition to a building permit, a construction project may require separate permits for electrical work, plumbing, heating and fire sprinklers. Counting every permit could mean counting the same house four or five times, with more complicated projects carrying greater weight in our analysis.

We therefore keep only Residential Building Permit and Commercial Building Permit records.

## Why we also count addresses

Filtering to building permits is not enough on its own. A large development files one building permit per house, on the same day, at the same address. In December 2021 a single project at 2001 Beach Street was issued 134 permits, more than a fifth of that month.

So wherever it matters we count distinct addresses as well as permits. Both numbers are real and they answer different questions: permits measure how much paperwork reached the city, addresses measure how many separate construction projects were involved. Notebook 05 reports both side by side and checks that the address count is not sensitive to how the city writes an address.

## The columns that matter

| Column | What we use it for |
|---|---|
| `permitissuedate` | Identifies when the city issued the permit and whether it met the tax deadline. |
| `permitdescription` | Distinguishes residential permits from commercial permits. |
| `typeofwork` | Separates New Construction from Addition and/or Alteration, which is what makes the comparison group possible. |
| `address` | Groups permits into separate construction projects. |
| `opa_account_num` | Links permit records to property assessments, as `parcel_number`. |
| `censustract` | Connects permit records to neighborhood values. The permit file stores the full six digit code, like 035200, while the assessment file stores the short form, 352. |
| `zip` | Links to IRS income data. Some rows carry the four digit extension, so we take the first five characters. |

## cleaned/

The file `monthly_new_construction_2020_2024.csv` contains 57 rows, covering every month from April 2020 through December 2024. Each row holds the residential permit count, the number of separate residential addresses those permits covered, and the commercial permit count. Notebook 03 produces this file.

We deliberately start in April 2020 rather than 2016 because Philadelphia changed its permit records system during that period. The older records use different classifications, making direct comparisons unreliable. Notebook 02 explains how we identified this problem and selected our starting date.
