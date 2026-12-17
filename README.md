# What happens when a tax break ends?

Philadelphia’s ten-year abatement and the December 2021 deadline.

COMM 1280, Data Science for Communication, Fall 2026. Jesus Aguirre and Lisandro Collazo.

## The question

For nearly twenty years, Philadelphia offered developers a generous deal: build a home and pay no property tax on the new building for ten years. City Council eventually reduced the abatement and added a 1% tax on residential construction. Both changes took effect on January 1, 2022, which gave developers until December 31, 2021, to secure their permits under the old deal.

We wanted to know how developers responded. Did they race the clock, and did building go back to normal once the deadline passed?

## What we found

We pulled every residential building permit Philadelphia issued between 2016 and 2024, counted new construction month by month, and then compared the city against the four Pennsylvania counties that border it, which never had the abatement.

Developers raced the clock. A normal month in 2021 brought 98 permits across about 85 separate addresses. December 2021 brought 642 permits across 385 addresses. January 2022 brought 36.

The rush did not pay for itself. Developers pulled roughly 388 projects forward, but over the next three years the city issued about 1,722 fewer permits than its old pace would predict. The hole is more than four times the size of the rush. Most of that building did not move earlier. It never happened at all.

The tax change is the reason, not interest rates. Builders in Bucks, Chester, Delaware and Montgomery counties borrow at the same rates and hire the same trades, and nothing changed for them on January 1, 2022. None of the four rushed the deadline, and all four are still building at about 90% of their old pace. Philadelphia is at 44%. Roughly four fifths of Philadelphia’s decline cannot be explained by anything other than the policy.

Our conclusion is that ending the abatement did not reschedule construction in Philadelphia. It reduced it, and three years later the city had not recovered.

## What changed our direction

Three things we got wrong at first, and fixed:

1. Philadelphia switched permit record systems in March 2020, which made the earlier years look like a thirtyfold construction boom that never happened. Everything here starts in April 2020.
2. Our first comparison group was commercial construction, which fell apart once we found that 71% of "commercial" new building permits sit on residential or mixed-use parcels.
3. The comparison that worked was the suburbs, because the abatement is a City of Philadelphia program and the surrounding counties never had it.

## What is in this repository

`data/` holds the permit, property and income files exactly as we downloaded them, plus the cleaned monthly construction counts.

`data_analysis/` holds five notebooks, numbered in the order they run. They collect the permit records, test what those records can and cannot support, measure the December rush and the years after it, look at which neighborhoods rushed hardest, and compare Philadelphia with its suburbs.

`data_story/` holds the written piece for a general reader, and a song called "December Nights," our own words set to "Summer Nights" from Grease.

`presentations/` holds our slides, as PowerPoint files and PDFs.

## Where the data comes from

Building permits and property assessments come from the City of Philadelphia through OpenDataPhilly. Suburban permit counts come from the Census Bureau’s Building Permits Survey. Neighborhood income comes from the Internal Revenue Service’s Statistics of Income, by ZIP code.

We also read Philadelphia City Council bills 190944-A, 200366, 200556 and 200653, along with the Office of Property Assessment’s rehab abatement application, to work out which permits each policy actually touched.

Full citations appear on the references slide of our presentations.
