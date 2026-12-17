# Data

[Back to the project overview](../README.md)

Every file here was downloaded by a notebook. We have not typed in or edited a single record by hand.

## raw/

| File | Rows | What it is |
|---|---:|---|
| [new_construction_building_permits_2016_2024.csv](raw/new_construction_building_permits_2016_2024.csv) | 9,486 | Every new construction building permit the city issued from 2016 to 2024. The foundation of the project. |
| [all_permits_by_year_2016_2024.csv](raw/all_permits_by_year_2016_2024.csv) | 9 | Total permits issued each year against the number marked new construction. This is what told us a records change from a building boom. |
| [permit_record_system_by_month_2016_2024.csv](raw/permit_record_system_by_month_2016_2024.csv) | 108 | Monthly permits split by which computer system recorded them. Shows when the city switched over. |
| [property_assessments.csv](raw/property_assessments.csv) | 4,586 | One row per parcel that appears on a residential new construction permit. Carries market value and the exempt building value, which is the abatement itself. |
| [tract_median_home_value.csv](raw/tract_median_home_value.csv) | 320 | Median home value for each census tract. Used to sort neighborhoods by how expensive they are. |
| [irs_income_by_zip_2021.csv](raw/irs_income_by_zip_2021.csv) | 201 | Tax returns and total income for each Pennsylvania ZIP code. Only 43 of them show up in Philadelphia permits. |
| [census_building_permits_by_county_2020_2024.csv](raw/census_building_permits_by_county_2020_2024.csv) | 300 | Single family buildings permitted each month in Philadelphia and the four counties beside it, with a second column saying whether the county filed its return or the Bureau estimated it. |
| [alteration_building_permits_2020_2024.csv](raw/alteration_building_permits_2020_2024.csv) | 25,855 | Permits to alter an existing building. These are our comparison group inside the city. |

## cleaned/

[monthly_new_construction_2020_2024.csv](cleaned/monthly_new_construction_2020_2024.csv) has 57 rows, one for every month from April 2020 to December 2024. Each row holds the residential permit count, the number of separate addresses those permits covered, and the commercial permit count.

It starts in April 2020 rather than 2016 because the city changed permit systems partway through, and the older records are not counted the same way.

## Two things worth knowing about permits

One house makes several permits. A project needs separate permits for electrical work, plumbing, heating and sprinklers. We keep only building permits, so one house is not counted five times.

One permit is also not one project. A large development files one building permit per house, on the same day, at the same address. 2001 Beach Street alone was issued 134 permits in December 2021. So wherever it matters, we count separate addresses as well as permits.

## The columns we use

| Column | What we use it for |
|---|---|
| `permitissuedate` | When the city issued the permit, and whether it beat the deadline |
| `permitdescription` | Residential against commercial |
| `typeofwork` | New construction against alteration, which is what makes the comparison group possible |
| `address` | Groups permits into separate projects |
| `opa_account_num` | Links a permit to its property assessment, where it is called `parcel_number` |
| `censustract` | Links to neighborhood values. The permit file stores the full code, 035200, and the assessment file the short form, 352 |
| `zip` | Links to the IRS income data. Some rows carry the four digit extension, so we take the first five characters |

## Where it comes from

Permits and property assessments come from the City of Philadelphia through OpenDataPhilly, from the public endpoint at `https://phl.carto.com/api/v2/sql`. The permit files were downloaded on 24 November 2026 and the rest on 3 December 2026.

Suburban permit counts come from the Census Bureau’s Building Permits Survey. Income comes from the IRS Statistics of Income, 2021 ZIP code data.
