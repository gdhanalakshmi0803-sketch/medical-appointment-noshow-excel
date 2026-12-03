# Medical Appointment No-Show Dashboard

![Dashboard](dashboard.png)

An Excel project analysing 110,526 medical appointments to understand why patients miss appointments and what a clinic can do about it.

**Data source:** [Medical Appointment No Shows, Kaggle (2016)](https://www.kaggle.com/datasets/joniarroba/noshowappointments)
**Tools:** Excel (PivotTables, slicers, charts, formulas)

## Headline numbers
- Total appointments: 110,526
- Missed appointments: 22,319
- No-show rate: 20.2%

## What I did
- Cleaned the dataset and added helper columns: no-show flag, lead days (days between booking and appointment), lead-time band, age group, weekday and attendance status.
- Built PivotTables for no-show rate by waiting time, age group, neighbourhood and SMS reminder.
- Built a dashboard with KPI cards, charts and slicers.
- Created a neighbourhood lookup that shows each area's no-show rate against the overall rate and its rank in the Top 10 (areas with at least 200 appointments).
- Compared SMS vs no-SMS inside each waiting-time band and tested the difference with a chi-square test.

## Findings
- Overall, 20.2% of 110,526 appointments were missed.
- Waiting longer means more no-shows: same day is about 5%, but 15+ days is about 33% overall (37% without SMS).
- The raw data makes SMS look bad (27.6% missed with SMS vs 16.7% without), but this is misleading because SMS is sent mostly for long-wait appointments.
- When I compare the same wait band, SMS recipients missed fewer: in the 15+ day band it was 30% with SMS vs 37% without (p = 2.87E-35).
- Teenagers (26.6%) and young adults (23.8%) miss the most; seniors miss the least (15.2%).

## Recommendation
Focus reminders and overbooking on appointments booked far ahead, where no-shows are highest.

## Files
- `NoShow_Project.xlsx`: dashboard, pivot tables, lookup and findings sheets (open in desktop Excel)
- `dashboard.png`: screenshot of the dashboard

## Author
G.DHANALAKSHMI | gdhanalakshmi0803@gmail.com
