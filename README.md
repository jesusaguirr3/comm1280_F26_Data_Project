# What happens when a tax break ends?

Philadelphia’s ten-year abatement and the December 2021 deadline.

COMM 1280, Data Science for Communication, Fall 2026. Jesus Aguirre and Lisandro Collazo.

## The question

For nearly twenty years, Philadelphia offered developers a deal. Build a home, and pay no property tax on the new building for ten years.

City Council cut that deal back. They also added a 1% tax on residential construction. Both changes started on January 1, 2022. That gave developers until December 31, 2021 to get their permits under the old rules.

We wanted to know what developers did about it. Did they race the clock? And did building go back to normal once the deadline passed?

## What we found

We pulled every residential building permit the city issued from 2016 to 2024. We counted new construction month by month. Then we compared Philadelphia against the four Pennsylvania counties next to it, which never had the abatement.

Developers raced the clock. A normal month in 2021 brought 98 permits across about 85 addresses. December 2021 brought 642 permits across 385 addresses. January 2022 brought 36.

The rush did not pay for itself. Developers pulled about 388 projects forward. But over the next three years the city issued about 1,722 fewer permits than its old pace would predict. The hole is more than four times the size of the rush. Most of that building did not just move earlier. It never happened.

The tax change is the reason, not interest rates. Builders in the suburbs borrow at the same rates and hire the same crews. Nothing changed for them in January 2022. None of the four counties rushed the deadline. All four are still building at about 90% of their old pace. Philadelphia is at 44%.

So about four fifths of Philadelphia’s drop comes down to the policy itself.

Our conclusion is that ending the abatement did not push construction later. It reduced it. Three years on, the city has not recovered.

## What changed our direction

Three things we got wrong at first.

1. Philadelphia switched permit record systems in March 2020. That made the earlier years look like a huge construction boom that never happened. Everything here starts in April 2020.
2. We first tried comparing new homes against commercial construction. That failed. 71% of the city’s "commercial" new building permits sit on residential or mixed-use lots.
3. The comparison that worked was the suburbs. The abatement is a city program, so the counties around Philadelphia never had it.

## What is in this repository

### [data](https://github.com/jesusaguirr3/comm1280_F26_Data_Project/tree/main/data)

Every permit, property and income file exactly as we downloaded it, plus the cleaned monthly counts the analysis runs on. Nothing in here was typed in or edited by hand. [What each file holds, and how many rows.](https://github.com/jesusaguirr3/comm1280_F26_Data_Project/blob/main/data/README.md)

### [data_analysis](https://github.com/jesusaguirr3/comm1280_F26_Data_Project/tree/main/data_analysis)

Five notebooks that run in order, from pulling the raw permits to the comparison that separates the tax change from the economy. Each one is written to be followed without reading the code, and every chart and table is saved in the file, so nothing has to be run to see the results.

1. [Collecting the permit records](https://github.com/jesusaguirr3/comm1280_F26_Data_Project/blob/main/data_analysis/01_collect_permit_data.ipynb). Pulls every permit from the city’s public endpoint and sets the filter the rest of the project depends on.
2. [Checking what the records can and cannot show](https://github.com/jesusaguirr3/comm1280_F26_Data_Project/blob/main/data_analysis/02_data_quality_and_coverage.ipynb). Finds the records system switch that makes anything before April 2020 unusable, and explains what that costs us.
3. [The December rush, and the years after it](https://github.com/jesusaguirr3/comm1280_F26_Data_Project/blob/main/data_analysis/03_the_deadline_effect.ipynb). Measures the spike, then asks whether the deadline moved building or lost it.
4. [Which neighborhoods rushed hardest](https://github.com/jesusaguirr3/comm1280_F26_Data_Project/blob/main/data_analysis/04_assessments_and_neighborhoods.ipynb). Tests whether the rush tracked how much the tax break was worth, and how many of those sites were ever built on.
5. [Philadelphia against its suburbs](https://github.com/jesusaguirr3/comm1280_F26_Data_Project/blob/main/data_analysis/05_finding_a_comparison_group.ipynb). The comparison group that answers the question, plus every check we ran to try to break the result.

### [data_story](https://github.com/jesusaguirr3/comm1280_F26_Data_Project/tree/main/data_story)

- Blog: [Last Call at the Permit Office](https://github.com/jesusaguirr3/comm1280_F26_Data_Project/blob/main/data_story/data_story.md). Our blog, which digs into the whole thing, from what a property tax abatement actually is to what Philadelphia lost when it ended one. About a ten minute read, with three charts.
- Creative media output: [December Nights](https://github.com/jesusaguirr3/comm1280_F26_Data_Project/blob/main/data_story/december_nights.mp4). Our remix of "Summer Nights" from Grease, rewritten and sung by the two of us, which runs through the story of the deadline in about three and a half minutes. Every figure in it is one of ours. [The lyrics, and where each number comes from.](https://github.com/jesusaguirr3/comm1280_F26_Data_Project/blob/main/data_story/december_nights_song.md)

### [presentations](https://github.com/jesusaguirr3/comm1280_F26_Data_Project/tree/main/presentations)

- [Final presentation](https://github.com/jesusaguirr3/comm1280_F26_Data_Project/blob/main/presentations/COMM%201280%20-%20Final%20Presentation.pdf). Nine slides. The policy change, the four datasets, the December rush, whether building moved or was lost, the suburban comparison group, where the rush was biggest, and what we can and cannot say.
- [Initial presentation](https://github.com/jesusaguirr3/comm1280_F26_Data_Project/blob/main/presentations/COMM%201280%20-%20Initial%20Presentation.pdf). Six slides from November, setting out the question and our first look at the spike, ending with the four things we said we would do next.

Both are in the folder as PowerPoint files as well as PDFs.

### [REFERENCES.md](https://github.com/jesusaguirr3/comm1280_F26_Data_Project/blob/main/REFERENCES.md)

Every source behind the project in APA, with a note under each one saying where we used it.

### [AI_USAGE.md](https://github.com/jesusaguirr3/comm1280_F26_Data_Project/blob/main/AI_USAGE.md)

How we used AI on this project, which tool, and what we used it for.

## Where the data comes from

Building permits and property assessments come from the City of Philadelphia, through OpenDataPhilly. Suburban permit counts come from the Census Bureau’s Building Permits Survey. Neighborhood income comes from the IRS Statistics of Income, by ZIP code.

We also read Philadelphia City Council bills 190944-A, 200366, 200556 and 200653, along with the Office of Property Assessment’s rehab abatement application. Those told us which permits each policy actually touched.

Full citations for every source, with a note on where each one is used, are in [REFERENCES.md](REFERENCES.md). They are also on the references slide of our presentations.
