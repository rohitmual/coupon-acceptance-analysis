# Will Customers Accept the Coupon?

[Link to Jupyter Notebook](./prompt.ipynb)

## Overview
This project looks at what makes people accept or reject mobile coupons while driving. The data comes from a survey on Amazon Mechanical Turk via the UCI Machine Learning Repository. I'm trying to figure out what factors influence whether someone will actually use a coupon that gets sent to their phone.

## Dataset
The data describes various driving scenarios including:
- **Destination**: Where the driver is going
- **Time**: When the coupon was offered (7AM, 10AM, 2PM, 6PM, 10PM)
- **Weather**: Sunny, rainy, or snowy conditions
- **Temperature**: 30°F, 55°F, or 80°F
- **Passenger**: Alone, with partner, kid(s), or friend(s)
- **Coupon Type**: Bar, Coffee House, Restaurant(<$20), Restaurant($20-$50), Carry out & Take away

Responses are labeled as:
- **Y = 1**: Driver accepts coupon (either "right away" or "later before expiration")
- **Y = 0**: Driver rejects coupon

## What I Found

### Overall Results
About 57% of people accepted the coupons. That's pretty good, but there's definitely room for improvement if we target the right people.

### Different Coupon Types
Acceptance rates varied a lot by coupon type:
1. **Carry out & Take away**: Highest acceptance (~73%)
2. **Restaurant(<$20)**: Strong performance (~70%)
3. **Coffee House**: Moderate acceptance (~50%)
4. **Restaurant($20-$50)**: Lower acceptance (~44%)
5. **Bar**: Lowest acceptance (~41%)

### Bar Coupons

Only 41% of bar coupons got accepted - the lowest of all coupon types.

#### Who accepts bar coupons?

The biggest factor is whether someone already goes to bars regularly:
   - People who hit bars >3 times/month: **77% accepted**
   - People who go ≤3 times/month: **37% accepted**
   - That's a huge 40 point difference!

Past behavior is clearly the best predictor here.

Other interesting findings:
   - Older bar-goers (>25) who visit regularly: 69% acceptance
   - Having kids in the car kills acceptance rates
   - People who eat at cheap restaurants a lot are more likely to accept
   - Single/partnered people accept way more than widowed drivers

#### What this means:
- Target people who already go to bars regularly
- Don't send bar coupons when kids are in the car
- Evening hours (6PM-10PM) work best
- Focus on the social/friend aspect

### Coffee House Coupons

About 50% accepted - middle of the pack.

#### Main Takeaways:

**Visit frequency matters here too:**
   - Regular coffee drinkers (≥1/month): 68% accepted
   - Occasional/never: 45% accepted

**Timing is huge for coffee:**
   - Morning (7-10AM) has the best acceptance
   - Makes sense - that's when people want coffee!
   - Way more important than for bars

**Other stuff:**
   - Longer expiration (1 day) beats short (2 hours)
   - Younger people (21-31) are way more likely to accept
   - Students and young professionals are the sweet spot
   - Location matters - needs to be on their route
   - Weather doesn't really matter

#### Recommendations:
- Target regular coffee shop goers
- Send in the morning (7-10AM)
- Give people a day to use it, not just 2 hours
- Focus on younger professionals/students
- Only send if the shop is on their way

## Big Picture

**What works across all coupon types:**
1. Past behavior is king - if they already go to that type of place, they'll use the coupon
2. Location/convenience is huge - it needs to be on their route
3. Timing matters - send coffee coupons in the morning, bar coupons at night
4. Kids in the car = no to bars (obviously)

**Differences I noticed:**
- Coffee is way more time-sensitive than bars
- Age matters more for coffee (younger crowd) than bars
- Bar coupons work better with friends, coffee works either way
- Expiration time matters more for coffee

## What Should Companies Do?

Based on what I found, here's what would work:
1. Use past behavior to target people - it's the best predictor
2. Send coupons at the right time (morning for coffee, evening for bars)
3. Only send if the place is actually on their route
4. Don't send bar coupons when kids are in the car
5. Give people longer to use it (1 day is better than 2 hours)

## Ideas for More Research:
- Test different discount amounts to see if that changes anything
- Look at seasonal patterns (maybe coffee in winter, outdoor bars in summer?)
- See what happens if someone gets too many coupons
- Test sending coupons based on actual meal times

## How I Did This

Started with about 12,700 survey responses. Dropped rows with missing data and ended up with around 12,000 clean records - still plenty to work with.

Used Python for everything:
- pandas for data analysis
- matplotlib and seaborn for plots
- Jupyter notebook for the whole workflow

Basically just looked at acceptance rates across different groups, made a bunch of visualizations, and looked for patterns. Focused on bar coupons and coffee coupons since they showed interesting differences.

## Visualizations
The `images/` directory contains:
- Coupon distribution across types
- Temperature distribution
- Acceptance rates by various factors (time, weather, passenger, expiration)
- Bar coupon specific analyses
- Coffee house coupon specific analyses

## Files
- `prompt.ipynb`: Main Jupyter notebook with complete analysis
- `data/coupons.csv`: Raw dataset
- `images/`: Generated visualizations
- `README.md`: This file

## Bottom Line

The data shows pretty clearly that you can predict who'll use a coupon based on their past behavior and the situation. If you want better acceptance rates:
- Send to people who already go to that type of place
- Time it right (coffee AM, bars PM)
- Make sure it's convenient (on their route, enough time to use it)
- Don't send bar coupons when kids are in the car

Doing this right could probably boost acceptance rates by 20-40%.

---

Data from UCI Machine Learning Repository
UC Berkeley ML/AI Course - Assignment 5.1
