# Going 6 Over in Chicago Now Costs $35. Here's What That Did

*By Patrick Castrechini · CS-130: Intro to Programming in Python · December 10 2026*

Imagine you are running late for work. You are going a few miles over the limit, no cop in sight, and you think you are fine. Then a ticket shows up in the mail anyway.

I wanted to see if dropping the line from 10 over to 6 over made Chicago speed cameras unfair. Could we possibly have an unfair system at play?

## The Jump in March 2021

I used the Speed Camera Violations file from the [Chicago Data Portal](https://data.cityofchicago.org). After cleaning it I had 505,859 rows, each one a camera's ticket count for one day, covering July 2014 through September 2026. The first chart shows total violations per month, and the dashed line marks March 2021, when the threshold dropped from 10 mph over to 6 mph over. Look at what happens right at that line. The line jumps up and never comes back down. That is the whole story in one picture.

![Total violations per month with the March 2021 threshold change](images/monthly_violations.png)

In the year before the change, from March 2020 to February 2021, Chicago averaged about 62,152 violations a month. In the year after, from March 2021 to February 2022, it averaged about 280,906. That is a 352% increase. I do not think the rule change proves this by itself, but the timing lines up too well to ignore. The camera count barely moved, from 124 in February 2021 to 138 in March 2021. That small change cannot explain a jump that big.

Most drivers I know assume there is an unwritten rule that cops will leave you alone unless you are about 10 over. The 2021 change broke that rule. Now any ticket for 6 to 10 over costs [$35](https://www.thelegalguide.org), and that whole band is new. Going 11 or more over still costs $100, so the new part is the space right above the old line, where a lot of normal driving lives.

Someone could say COVID messed up the numbers, so I checked that too. From March 2019 to February 2020 Chicago averaged 72,582 a month, and from March 2023 to February 2024 it averaged 192,766. That is still 165.6% higher with the pandemic out of the picture.

Then there is what happened year to year. Chicago had 800,594 violations in 2020 and 3,077,604 in 2021. Honestly, that is the moment it explodes. The numbers then slid for a few years, down to 2,239,667 in 2024. Then in 2025 they went back up to 2,444,752. So this is not a spike that faded. Whatever changed in 2021 is still with us, and the trend turned upward again last year.

## A Few Cameras Do Most of the Damage

The second chart looks at where tickets happen, not when. It shows the camera locations with the most total violations. I kept coming back to this chart because it made the fairness question feel more personal. If you drive the same route every day, one bad spot can follow you for years.

![Top camera locations by total violations](images/top_cameras.png)

I found 241 camera addresses in the data. The top 10 gave out 26.6% of all tickets. That means a small number of spots do a big share of the work. One address stands out way above the rest. That is 445 W 127TH, with 797,823 violations. That is a lot of mail for one stretch of road.

If you drive past that address every day, you probably know the feeling. You slow down, you watch your speed, and you still worry. So I kept asking myself if that spot is making anyone safer, or if it is just a trap on a route people cannot avoid. Nothing in my data answers that. It does not say how fast anyone was going, and it does not record when a camera is broken. So I cannot tell if that spot is catching speeders or catching everyone.

## Weekends Are When Cameras Get Busy

The last chart breaks the data down by day of the week. It shows the average violations per camera per day. I expected weekdays to be worse because of rush hour. I was wrong.

![Average violations per camera per day by day of the week](images/day_of_week.png)

Monday averages 39, Tuesday 37, Wednesday 38, Thursday 39, and Friday 41. Saturday jumps to 57 and Sunday is also 57. So the two weekend days are about 50% busier than the middle of the week, and every weekday sits in a tight band between 37 and 41. That flat weekday stretch is almost as interesting as the weekend jump. Traffic is heaviest Monday through Friday, but ticket numbers barely move across those five days. Then the weekend arrives and the cameras get busier than any day when people are commuting.

My guess is that roads are emptier on weekends, so people drive faster and get caught more. But that is just a guess, because my data does not say why anyone was speeding. What it does show is that this pattern holds across eleven years of records. If you are driving on a Saturday, you have probably felt that pull to go a little faster. The data says that is exactly when the cameras are waiting.

## What Should Change

Basically, I think Chicago should add a grace buffer or go back to ticketing at 10 over. The unwritten rule exists for a reason, and people plan their driving around it. If the city wants to keep the 6 mph line, it should at least give warnings first. A first ticket in the mail for going 7 over feels like a gotcha, not a lesson. I would rather see a warning than a $35 bill for a small mistake.

At the worst spots, the city should fix the road instead of ticketing forever. If one address can rack up 797,823 violations over eleven years, something about that spot is not working. Maybe the speed limit is wrong there, or the road needs a redesign. The city should also publish which cameras actually reduced crashes. If a camera is not making people safer, why is it still there?

I still think about that drive when I am running late. I am going a few over, no cop in sight, and I wonder if a camera is watching. The data does not make me feel better about that. It makes me think the system needs to be fairer for people who cannot avoid the worst spots.

*Want to see how I got these numbers? Read the [methodology](methodology.md) or look through the [notebook](analysis.ipynb).*
