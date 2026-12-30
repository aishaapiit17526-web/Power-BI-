# Hotel Booking Dashboard

A Power BI dashboard comparing cancellations and booking trends for two types of hotel booking: Aviation and Complementary.

**Tools:** Power BI, Power Query, DAX

**Data:** [Hotel Booking Demand](https://www.kaggle.com/datasets/jessemostipak/hotel-booking-demand) from Kaggle, July 2015 to August 2017

## Dashboard

![Booking overview](overview.png.jpeg)

![Cancellation analysis](cancellation-analysis.png.jpeg)

![Operational and rate analysis](operational-analysis.png.jpeg)

## What I found

| | Aviation | Complementary |
| --- | --- | --- |
| Bookings | 227 | 702 |
| Cancellation rate | 19.8% | 12.5% |
| Average daily rate | 100.17 | 3.06 |
| Average lead time | 4.28 days | 13.6 days |
| Average length of stay | 3.57 nights | 1.66 nights |

Aviation bookings were cancelled more often, made closer to arrival and lasted longer.

## What I did

- Filtered the dataset to 980 Aviation and Complementary bookings, then removed 51 exact duplicates, leaving 929
- Labelled missing values clearly instead of deleting those bookings
- Built a star schema with one fact table and four dimension tables
- Wrote 9 DAX measures, including cancellation rate and average lead time

## Limits

- Aviation has far fewer bookings, so some monthly rates reach 100% from very small numbers. I added total bookings to the chart tooltip so this is visible.
- The dataset has no booking ID, so some removed duplicates may have been real bookings.
- The results cover two hotels only.

## Open it

Download the `.pbix` file and open it in Power BI Desktop.
