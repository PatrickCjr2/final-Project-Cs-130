# Caught on Camera: Chicago's Speed Camera Tickets

By Patrick Castrechini · CS-130: Intro to Programming in Python

This is my final project for CS-130. I looked into Chicago's speed cameras to see how many tickets they hand out and where. My assignment pointed to The Markup's GitHub repos as examples, so I organized this the same way they do. The story, the notes on how I did it, and all my code sit in one place so anyone can check my work.

**[Read the article here](article.md)**

## What I wanted to find out

In March 2021, Chicago started giving speed camera tickets to drivers going 6 mph over the limit. Before that, you had to be going 10 over. I wanted to answer three questions:

- Did the number of tickets go up after the change?
- Do a few cameras give out most of the tickets?
- Do some days of the week get more tickets than others?

## What I found

- Tickets went up by **352%**. Cameras averaged about 62,152 tickets a month in the year before the change and about 280,906 in the year after.
- It was not just more cameras. There were 124 cameras in February 2021 and 138 in March 2021, which is far too small a change to explain the jump.
- COVID does not explain it either. Comparing a year before the pandemic (March 2019 to February 2020) with a year after it (March 2023 to February 2024), tickets were still 165.6% higher.
- The tickets are not spread out. The top 10 cameras out of 241 locations gave out 26.6% of all of them, and the busiest camera, at 445 W 127TH, wrote 797,823 tickets by itself.
- Weekends are the busiest. Saturday and Sunday averaged 57 tickets per camera, while Monday through Thursday sat around 37 to 39.

## What's in this repo

- [`article.md`](article.md): the story of what I found
- [`methodology.md`](methodology.md): where the data came from, how I cleaned it, and what it cannot tell us
- [`analysis.ipynb`](analysis.ipynb): my notebook with all the code and the charts
- [`images/`](images/): the charts used in the article. They are `monthly_violations.png`, `top_cameras.png` and `day_of_week.png`
- `data/`: where the raw data file goes. I did not upload it because it is too big for GitHub.

## The notebook

Run it from top to bottom. Each cell depends on the one above it.

1. Load the file and check the shape.
2. Look at the types, the blank values and the summary statistics.
3. Clean the data with a `prepare_data` function: rename the columns, fix the dates, remove duplicates, make the month, weekday and year columns, fix the violations column, and drop the unfinished month.
4. Chart the monthly totals.
5. Compare the time periods before and after the rule change, plus a version that avoids the COVID years.
6. Print the yearly totals.
7. Count the cameras per month.
8. Chart the busiest cameras.
9. Chart the average tickets by day of the week.

## Running it yourself

1. Go to the [Chicago Data Portal](https://data.cityofchicago.org), search for "Speed Camera Violations," and download it as a CSV.
2. Rename the file `Speed_Camera_Violations.csv` and put it in the same folder as the notebook.
3. Open the notebook in Jupyter and run every cell from top to bottom. All you need is pandas and matplotlib, which both come with Anaconda.

## What I could not answer

The data shows where tickets were given out, not who got them, what the fine was or where those drivers live. So I can say which cameras and which days produce the most tickets, but not which areas are paying most or how much these tickets are actually costing people. That would take a different dataset.
