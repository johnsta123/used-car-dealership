# used-car-dealership
## Overview - What Drives the Price of a Car?
Assignment Notebook https://github.com/johnsta123/used-car-dealership/blob/main/prompt_II.ipynb

The goal is to understand which factors make a car more or less expensive. The analysis will give the client, a used-car dealership, clear recommendations on what consumers value in a used car. The project follows CRISP-DM, the industry-standard process for data projects.

## Dataset
A dataset from Kaggle vehicles csv file is used for this analysis.

### Visualization 
Used Seaborn, Matplotlib and pandas to visualize used-car data across data analysis, data preparation and regression modeling.

### Modeling Techniques Used

- Multiple regression models
- Cross-validation of models
- Hyperparameter tuning with grid search
- Interpretation of model coefficients
- Interpretation of evaluation metrics
- Clear identification of the evaluation metric

Features used: age, mileage, cylinders, manufacturer, condition, fuel, title status, transmission, drive, type, paint color and state.
Validation: The data was split 80% for training and 20% for testing. Each model's settings were tuned with 5-fold cross-validated grid search on the training data only. The test set was held out from all tuning and used only for final evaluation.

## Findings
## The Question and the Data

The question was simple: **which features of a used car raise or lower its price, and by how much?** The answers are meant to guide what to buy for the lot and how to price it.

I started from **426,880** used-car listings from Craigslist across the US. After cleaning, **207,511** remained:

| Step | Listings removed | Remaining |
|:---|---:|---:|
| Missing price, year, make or mileage | 21,803 | 405,077 |
| Unrealistic values (price under \$500 or over \$150,000, built before 1980, over 400,000 miles) | 45,077 | 360,000 |
| Duplicate reposts of the same car | 152,489 | 207,511 |

More than a third of all listings were the same car posted again, often in several cities. Removing them keeps any one seller from skewing the results.

## Recommendations and Additional findings for each model are documented in the notebook.

## Next Steps

### 1. Refresh with current data

The listings are from **2021–22**, when used-car prices were unusually high because of chip shortages and low new-car supply. Dollar figures from that period may not hold today. Percentage effects, like 4WD being worth about 32% more, change more slowly but could still shift.

The listings also show **asking prices**, what sellers hoped to get. The dealers' own **sales records** show what cars actually sold for, which is what matters for buying and pricing decisions.

> **In practice:** rerun the same notebook on newer data. The cleaning and modeling code doesn't need to change.

### 2. Add model and trim

Right now the model only knows the manufacturer, so "Ford" lumps together a \$15,000 Focus and a \$60,000 F-150 Raptor. That's the main reason predictions run low for cars over \$40,000: the model can't tell a high-end trim from a basic one.

> **In practice:** the `model` column has about 20,000 free-text values (`f-150 xlt`, `F150 Lariat 4x4`, …). Group them into base models (F-150, Camry, Civic), then add them as a feature. Target encoding works well for a feature with this many values.

### 3. Tighten the data

The evaluation found two data problems that hurt accuracy:

- **Placeholder mileage:** 2,636 cars at least three years old list under 1,000 miles, which is almost certainly a fake entry like 0 or 1. Treating these as missing stops the model from learning that "very low miles = cheap."
- **Sub-\$5,000 listings:** the model predicts about 1.7× their listed price, because many aren't genuine prices (parts cars, "make an offer," monthly payments). Raising the price floor or modeling them separately would fix the biggest error group.

### 4. Turn the model into an appraisal tool

This puts the work in the dealers' hands: a simple form or web app where staff enter a car's age, mileage, make, drivetrain, condition and so on, and get back:

- **A suggested list price**, from the Regression/gradient boosting model.
- **The reasons behind it**, e.g. "4WD +32%, 120k miles −15%," from the Ridge model or SHAP values.
