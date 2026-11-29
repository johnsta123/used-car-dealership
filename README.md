# used-car-dealership
## Overview - What Drives the Price of a Car?
Assignment Notebook https://github.com/johnsta123/coupon-analysis/blob/main/prompt.ipynb

The goal is to understand which factors make a car more or less expensive. The analysis will give the client, a used-car dealership, clear recommendations on what consumers value in a used car. The project follows CRISP-DM, the industry-standard process for data projects.

## Dataset
A dataset from Kaggle vehicles csv file is used for this analysis.

### Visualization 
Used Seaborn, Matplotlib and pandas to visualize used-car data across data analysis, data preparation and regression modeling.

## Findings
## The Question and the Data

The question was simple: **which features of a used car raise or lower its price, and by how much?** The answers are meant to guide what to buy for the lot and how to price it.

We started from **426,880** used-car listings from Craigslist across the US. After cleaning, **207,511** remained:

| Step | Listings removed | Remaining |
|:---|---:|---:|
| Missing price, year, make or mileage | 21,803 | 405,077 |
| Unrealistic values (price under \$500 or over \$150,000, built before 1980, over 400,000 miles) | 45,077 | 360,000 |
| Duplicate reposts of the same car | 152,489 | 207,511 |

More than a third of all listings were the same car posted again, often in several cities. Removing them keeps any one seller from skewing the results.
