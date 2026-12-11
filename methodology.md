# Methodology

## Data Source(s)
- I downloaded **Speed Camera Violations** from the City of Chicago Data Portal (https://data.cityofchicago.org) as a CSV on December 7, 2026. Each row shows how many tickets one camera gave out on one day.
- The file started with 506,727 rows and 9 columns. After cleaning, it had 505,859 rows covering July 2014 through October 2026.

## Data Preparation/Cleaning
- I changed all nine column names to lowercase with underscores instead of spaces. `VIOLATION DATE` became `violation_date` and `CAMERA ID` became `camera_id`. This made the names easier to type in code.
- I turned `violation_date` from text into a real date with `pd.to_datetime(..., errors='coerce')`. **0 rows** had dates that could not be read, so I did not lose any rows this way.
- I removed **2 duplicate rows** where the same `camera_id` and `violation_date` showed up twice. If I left them in, those two camera-days would have been counted twice.
- The `violations` column came in as text, which is why pandas showed `DtypeWarning: Columns (0: VIOLATIONS) have mixed types` when I loaded the file. The numbers also had commas in them, like `1,234`. I removed the commas with `.str.replace(',', '')` and then used `.astype(int)` to turn the column into whole numbers.
- I made three new columns from `violation_date`: `month` (like `2021-03`), `day_of_week` (like `Monday`) and `year`.
- I dropped October 2026 from the monthly and daily analysis because the download only covered part of that month. If I kept it, the last point on my monthly chart would have looked like a huge drop in tickets when it was really just a short month.
- After cleaning, the data went from 506,727 rows to **505,859 rows**.

## Assumptions
- The rows run from July 2014 to October 2026, but the first and last years are not complete. 2014 only has July onward, and 2026 stops in October.
- I treated the `violations` number as the tickets given out that day. Some tickets were probably thrown out later, so this counts tickets given, not money actually paid.
- When a camera has no row for a day, I assumed it gave out zero tickets. It could have been turned off or broken instead.
- I assumed the 2 duplicate rows were mistakes and not two separate counts from the same day.
- I treated each `address` as one camera. That means the 241 addresses in my results are 241 cameras.
- I assumed the twelve months before March 1, 2021 and the twelve months after are fair to compare, since both are full years.
- To check whether COVID caused the increase, I compared March 2019 to February 2020 with March 2023 to February 2024. I picked those because 2019 came before the pandemic and traffic was back to normal by 2023.
- Grouping by address assumes each address is spelled the same way every year. If one camera's address is written two ways, it would be counted as two cameras.

## Limitations
- In my year-by-year comparison I left out 2014, 2015 and 2026, so the comparison only covers 2016 through 2025. I did this because the program was new in 2014 and 2015, and a program still being built out will not have the same yearly totals as one that is fully running. 2026 also stops in October, so it is not a full year either.
- Because of that, any single-year total I report is only a full-year figure for 2016 through 2025. My monthly and daily charts use the whole July 2014 to October 2026 range, since those do not compare one year against another.
- COVID-19 changed how much people drove in 2020 and 2021, which are the same years the rule changed. I compared two time periods on either side of the pandemic to test this, and tickets were still 165.6% higher afterward. So the pandemic does not explain the whole increase, though those two years are still harder to read than the years around them.
- The data shows where tickets were given out, not who got them or where those drivers live. So I cannot say which neighborhoods pay the most.
- The city does not record when a camera is broken or off. A slow day might mean a broken camera instead of safer drivers. July 2026 is an example: only 174 cameras reported that month, compared with 204 the month before.
- The data does not say how fast anyone was going. So a camera with a lot of tickets does not tell me how far over the limit those drivers were.
- The `camera_id` column has 5 blank values, so a few rows cannot be tied to a specific camera.
- The city updates this data over time. Someone who downloads it later might get slightly different numbers than mine.
