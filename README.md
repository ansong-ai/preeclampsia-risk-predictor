# Pre-eclampsia Risk Predictor

A small machine learning project that estimates the likelihood of pre-eclampsia from information available at an antenatal visit, using published data from women in Ghana.

> **Not medical advice.** This is a learning and portfolio project. It has not been clinically validated and must not be used to diagnose, screen or treat anyone. Anyone who is pregnant and has a severe headache, vision changes, swelling of the face or hands, upper abdominal pain or a fit should go to a hospital immediately.

**Status:** in progress. Started January 2027. No results yet.

## Why this project

Pre-eclampsia is a leading cause of maternal death in sub-Saharan Africa. Many prediction models rely on tests that are hard to get in low-resource clinics. This project asks a simpler question: how far can routine antenatal information take us, and where does it fail?

## Data

**Main dataset:** supporting data (S1 File) from a multicentre cross-sectional study in the Central Region of Ghana.

- 1,174 women analysed, of whom 103 (8.8%) had pre-eclampsia
- Source: PLOS ONE, 2023, 18(6): e0288079. https://doi.org/10.1371/journal.pone.0288079
- Open access under a Creative Commons Attribution licence

**Backup dataset:** UCI Maternal Health Risk, 1,013 records from rural Bangladesh, CC BY 4.0. https://doi.org/10.24432/C5DP5D

The backup predicts *general maternal risk level*, not pre-eclampsia. If it is used, this project will be renamed to match.

No private or patient data from my own work is used.

## Approach

1. Check the data: missing values, duplicates, coding, and whether the variables match the paper.
2. Choose features that are known **before** diagnosis, such as age, gravidity, parity and medical history.
3. Exclude anything that gives the answer away, including birth outcomes, mode of delivery, postpartum events and gestational hypertension.
4. Build a logistic regression baseline first, then compare it with a tree-based model.
5. Evaluate with stratified cross-validation.
6. Deploy the chosen model as a simple web app.

## How it will be judged

Only about 9 in 100 women in the data had pre-eclampsia, so accuracy is misleading: a model that always says "no" would score about 91%. Results will report:

- Sensitivity (how many true cases are caught) and specificity
- Precision-recall AUC and ROC AUC
- Calibration (whether a predicted 20% risk really means about 20%)
- Confidence intervals, because there are only 103 cases

## Known limitations

- The study is cross-sectional, so the model finds patterns linked to pre-eclampsia. It cannot prove that it predicts it in advance.
- The number of cases is small.
- The data comes from one region of Ghana and may not apply elsewhere.

## Milestones

- [ ] 10 January: data downloaded, checked and described
- [ ] 17 January: baseline model and evaluation
- [ ] 24 January: second model, comparison and error analysis
- [ ] 31 January: web app live and write-up published

## Author

**Ransford Ansong Boateng**, clinical pharmacist and AI engineer building tools for women's health in Ghana.
