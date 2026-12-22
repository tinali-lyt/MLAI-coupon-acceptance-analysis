# Will the Customer Accept the Coupon?

## Project Overview
This project looks at what makes a driver accept or reject a coupon sent to their phone while driving, using a survey in which drivers were shown different driving scenarios and asked whether they would use a coupon for a nearby bar, coffee house, restaurant, or takeout place.

**Full analysis:** [coupon_acceptance_analysis.ipynb](coupon_acceptance_analysis.ipynb)

## Data
The data comes from a survey on Amazon Mechanical Turk, shared through the UCI Machine Learning Repository. Each row represents one driver given one driving scenario (destination, time of day, weather, passengers, coupon type, and more), user attributes, contextual attributes, and coupon attributes, as well as if they accepted it or not. 

## Findings
1. **About 57% of coupons were accepted.** Overall, about 57% of coupons were accepted. Takeout (about 74%) and cheap-restaurant (about 71%) coupons were most likely to be accepted. Bar coupons (about 41%) were the least likely to be accepted.
2. **Driver habit matter for bar coupons.** Bar coupons were mostly accepted by people who already go to bars often. Drivers who go more than 3 times a month accepted about 76% of the time. They were rejected more often by people who rarely or never go to bars (about 37% acceptance).
3. **Driver habit matter for coffee house coupons.** Coffee house coupons were mostly accepted by people who already go to coffee house often (65-68% acceptance). They were more likely to be rejected by people who never go to coffee houses (only 18% acceptance).
4. **Timing, passenger, and destination matter for coffee house coupons.** Acceptance was highest at 10AM (64%), when driving with friends or a partner (57-60% vs. 43% alone), and with no urgent destination (58% vs. 36% going home).
5. **Convenience and expiration window matter for coffee house coupons.** When driving home or to work, acceptance was 53% if the coffee house was on the way versus 32% with the coffee house in the opposite direction. Coupons expiring in a day had higher acceptance than 2-hour coupons (58% vs. 43%).

## Recommendations
1. **Target existing coffee house customers.** Send coupons to drivers who already had the habit of going to Coffee House.
2. **Send coupons at the right time.** Send coupons in the late morning or early afternoon, when drivers are not going to an urgent place. Avoid sending coupons during commute times or late evening when drivers commute to work / home.
3. **Send coupons when it's convenient.** Send coupons when the coffee house is on the way to drivers' destination, especially during commutes.
4. **Send coupons with longer expiration window.** Send 1-day coupons instead of 2-hour coupons.
5. **Use passenger attribute.** Drivers traveling with friends or a partner are more likely to accept coupons.

## Next Steps
1. **Control for confounding factors.** Some attributes are tightly related to each other, such as time and destination as a person's destination is more like to be work during rush hours and home during evening. Test each attribute's impact holding all other factors the same helps.
2. **Collect more data for small subgroups.** Some groups like widowed drivers have small sample size. Need to collect more data before drawing conclusion.
3. **Reduce sample group bias.** If the survey is sent out in a specific place (online or offline), the dirvers are more likely to have certain features or behavior. Try to collect data from various places to reduce bias on outcome.
4. **Test in the real world.** The survey is only the assumption not the real customer behavior. Pick the attributes with the biggest impact, such as expiration and timing, and run an A/B test that holds other factors the same. Use a small sample over a set period, and test for statistical significance.
5. **Measure business outcomes.** Even though customers accept it, they might not actually use it. Go one layer deeper in survey question or in actual real-world test to see if drivers actually spend the money.
6. **Complete the analysis.** We only studied two coupon groups and part of the attributes. If there's time, complete the full analysis using the same methodology.

## Repository Contents
- `README.md`: this nontechnical report
- `coupon_acceptance_analysis.ipynb`: full analysis, charts, findings, and recommendations
- `data/coupons.csv`: survey dataset
