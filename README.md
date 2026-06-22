# Interest rate prediction
An end-to-end regression project predicting bank loan interest rates based on borrower profiles. This project features a deep dive into conditional outlier analysis and resolving dataset data leakage. The dataset source is: https://www.kaggle.com/datasets/laotse/credit-risk-dataset/data

## 🚀 Key Achievements
- Performend a **conditional IQR filtration loop** to catch hidden corporate policy exceptions.
- Increased model reliability by identifying and fixing severe train-test alignment issues.
- Achieved a stable baseline using Scikit-Learn's Linear Regression framework.

## 🛠️ Tech Stack
- **Languages:** Python
- **Libraries:** Pandas, NumPy, Scikit-Learn, Seaborn, Matplotlib

## 📊 Project Narrative & Breakthroughs
The scope of the project was in identifying a model to predict the loan interest rate based on the borrower profile. On several attempts it became clear that there are specific outliers altering the dataset and lowering the precision of the model. Correctly identifying these outliers helped me improve the precision. 

## 📈 Results
1. Interest rate is highly dependent on the Loan Grade and Person's Default status, which represents the risk of giving the loan.
2. The initial attempts to build the model resulted in the identification of the presence of multiple outliers in teh dataset that affect it's performance.
3. Since one of the most important factors was the loan grade, we created a model to clean-up teh outliers based on each grade.
4. After cleaning the dataset of outliers and repeating the regression, we managed to reach the R-aquare value of 91%, a more uniform distribution of the standard errors and a much precise prediction of the interest rate value.
