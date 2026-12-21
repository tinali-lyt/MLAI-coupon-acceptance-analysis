# Will the Customer Accept the Coupon?

## Project Overview
This project looks at what makes a driver accept or reject a coupon sent to their phone while driving. The data comes from a survey on Amazon Mechanical Turk (via the UCI Machine Learning Repository). In the survey drivers were given different scenarios (destination, time of day, weather, passenger, and more) and asked whether they would use a coupon for a nearby bar, coffee house, restaurant, or takeout place.

**Full analysis:** [coupon_acceptance_analysis.ipynb](coupon_acceptance_analysis.ipynb)

## Key Findings: Who Accepted and Who Didn't

**Overall**
- About 57% of coupons were accepted.
- Takeout (about 74%) and cheap-restaurant (about 71%) coupons were most likely to be accepted. Bar coupons (about 41%) were the least likely to be accepted.

**Bar coupons**
- **Accepted:** mostly by people who already go to bars often. Drivers who go more than 3 times a month accepted about 76% of the time.
- **Declined:** more often by people who rarely or never go to bars (about 37% acceptance) and by drivers with a child in the car (about 38%).

**Coffee house coupons (main focus)**
- **Accepted:** by people who already go to coffee house often (65-68% acceptance), at around 10AM or 2PM (late morning or early afternoon), when driving with friends or a partner, with no urgent destination, with a coffee house on the way, and when the coupon expiring in a day.
- **Declined:** by people who never go to coffee houses (only 18% acceptance), during early morning or in the evening (41-44%), when driving home or to work with the coffee house in the opposite direction (32%), and when the coupon expiring in 2 hours (43%).

| Factor | Higher acceptance | Lower acceptance |
|---|---|---|
| Coffee house visits | At least 1-3 times a month: 65-68% | Never: 18% |
| Time of day | 10AM: 64% | Evening: 41-43% |
| Passenger | Friends: 60%, partner: 57% | Alone: 43% |
| Destination | No urgent destination: 58% | Heading home: 36% |
| Coupon expiration | 1 day: 58% | 2 hours: 43% |

## Recommendations
1. **Target existing coffee house customers.** Send coupons to drivers who already had the habit of going to Coffee House.
2. **Send coupons at the right time.** Send coupons in the late morning or early afternoon, when drivers are not going to an urgent place. Avoid sending coupons during commute times or late evening when drivers commute to work / home.
3. **Send coupons when it's convenient.** Send coupons when the coffee house is on the way to drivers' destination, especially during commutes.
4. **Send coupons with longer expiration window.** Send 1-day coupons instead of 2-hour coupons.
5. **Use passenger attribute.** Drivers traveling with friends or a partner are more likely to accept coupons.

## Next Steps
The notebook lists suggested next steps.

## Repository Contents
- `README.md`: this nontechnical report
- `coupon_acceptance_analysis.ipynb`: full analysis, charts, findings, and recommendations
- `data/coupons.csv`: survey dataset