# Credit Risk Modelling – Probability of Default and Scorecard

## 1. Project Overview

This project focuses on developing an educational credit risk model to estimate the Probability of Default (PD) of customers using a traditional Weight of Evidence (WOE)-based Logistic Regression approach.

The objective was to understand the end-to-end modelling process, from data preparation and feature selection to PD estimation, credit scorecard development, and model monitoring.

## 2. Dataset Overview

| Description | Details |
|---|---:|
| Total observations | 100 customers |
| Training observations | 70 |
| Testing observations | 30 |
| Non-default customers | 70 |
| Default customers | 30 |
| Selected predictors | 10 |
| Target variable | Default_x |

The dataset was divided using stratified train/test splitting to preserve the default distribution.

## 3. Methodology

The project covered the following stages:

1. **Data Understanding:** Examined customer characteristics, target distribution, missing values, and variable distributions.
2. **Data Preparation:** Removed unnecessary identifiers and duplicate target columns, and performed stratified train/test splitting.
3. **Feature Engineering:** Created financial ratios such as Loan-to-Income, Balance-to-Income, and Account Closure Ratio.
4. **Feature Selection:** Used Information Value (IV), bin counts, and correlation analysis to shortlist predictors.
5. **WOE Transformation:** Converted selected predictors into Weight of Evidence values and calculated Information Value.
6. **PD Modelling:** Developed a Logistic Regression model to estimate customer Probability of Default.
7. **Model Evaluation:** Assessed performance using ROC-AUC, Gini, KS, confusion matrix, precision, recall, and calibration analysis.
8. **Scorecard Development:** Converted predicted PDs into illustrative credit scores and risk grades.
9. **Model Monitoring:** Demonstrated Population Stability Index (PSI) to compare predicted PD distributions.

## 4. Model Performance

The final Logistic Regression model produced the following test results:

| Metric | Result |
|---|---:|
| ROC-AUC | 0.6296 |
| Gini | 0.2593 |
| KS Statistic | 36.51% |
| Accuracy | 60.00% |
| Default Precision | 28.57% |
| Default Recall | 22.22% |
| Default F1-Score | 25.00% |
| PD Distribution PSI | 0.1920 |

The results indicate limited discriminatory power and weak identification of actual defaulters.

## 5. Why the Model Had Limited Predictive Performance

The primary limitation was the small dataset size.

Although the dataset contained 100 customers, only 70 observations were available for training and 30 for testing.

The training dataset contained just 21 default cases, while the test dataset contained 9.

This created several modelling challenges:

### A. Insufficient Default Observations

Logistic Regression needs sufficient examples of both default and non-default outcomes to estimate reliable relationships.

With only 21 defaults in the training dataset, the model had limited information to learn the characteristics associated with default.

### B. Unstable Model Coefficients

The model used 10 predictors with only 70 training observations and 21 default events.

This relatively high number of predictors compared with the available default cases increases the risk of overfitting and unstable coefficient estimates.

A different sample could produce substantially different coefficients and predicted PDs.

### C. Unreliable Feature Selection

WOE and IV analysis were performed on a relatively small sample.

Consequently, the calculated IV values and bin-level default rates may be sensitive to individual observations.

Some predictors may appear highly predictive in this dataset but may not demonstrate the same relationship in a larger population.

### D. Weak Generalisation

The model was tested on only 30 customers.

With just 9 actual defaults in the test set, correctly identifying or missing even a few customers can significantly change ROC-AUC, KS, precision, and recall.

Therefore, the evaluation results may not represent how the model would perform on a larger, unseen customer population.

### E. Limited Calibration Assessment

The small number of test observations also makes it difficult to establish whether predicted PDs accurately represent actual default probabilities.

A larger independent validation dataset would be required for a meaningful calibration assessment.

## 6. Additional Model Limitations

Apart from dataset size, the following limitations should also be considered:

- Predictor observation timing was not independently verified, creating a potential target leakage concern.
- The initial binning approach may not capture the most appropriate predictor-default relationships.
- The model used a single train/test split rather than repeated cross-validation.
- PSI was calculated using training and testing PD distributions rather than separate time-period datasets.
- The scorecard scaling and risk grades were illustrative rather than empirically validated.

## 7. Conclusion

The project successfully demonstrated the development of a traditional WOE-based Logistic Regression credit risk scorecard.

However, the model achieved an ROC-AUC of 0.6296 and default recall of 22.22%, indicating limited predictive performance.

The small sample size, particularly the limited number of default observations, restricted the model's ability to learn reliable default patterns and generalise to unseen customers.

The model should therefore be treated as an educational prototype rather than a production-ready credit risk model.

Future improvements should focus on obtaining a substantially larger dataset with more default observations, validating predictor timing, refining feature selection and binning, and performing robust out-of-sample validation.

**Key Learning:** Completing the modelling process does not necessarily produce a reliable predictive model. Data quality, sample size, predictor relevance, and validation are equally important in credit risk modelling.
