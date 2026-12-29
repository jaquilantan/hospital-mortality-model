# Can a model find the 2 in 100 who die?

Six models trained to predict in-hospital death from 25,000 MIMIC-IV admissions, and an honest look at what the best one misses.

![Three pages of the notebook](report/preview.png)

**[Read the lab notebook (PDF)](report/Mortality_Lab_Notebook.pdf)**

## What I found

- Guessing "survives" every time is **97.8% accurate** and finds nobody, so models are ranked on AUPRC.
- Tuned XGBoost did best: **AUPRC 0.572**, where random guessing gets 0.022. AUROC was 0.965.
- It caught **59 of 108 deaths** in the test set, with 46 false alarms.
- Full results are in `results/leaderboard.csv`. A full rerun in December 2026 gave the same numbers to four decimals.

## Limits

- **This isn't an admission-time model.** Length of stay, ICU days and final diagnosis counts are only known later. Short stays raise the predicted risk, which means the model is partly reading the outcome.
- **The cutoff was chosen on the test set**, so the 59 of 108 is probably a little optimistic.
- The test set has only 108 deaths. Cross-validated AUPRC was lower, at 0.496.
- It hasn't been validated and must not be used for patient care.

## Run it

You need [PhysioNet credentialed access to MIMIC-IV](https://physionet.org/content/mimiciv/) linked to your Google account, and your own Google Cloud project.

1. Open `mortality_model.ipynb` in Google Colab.
2. Set `BILLING_PROJECT` to your project.
3. Run all cells. The query scans about 1 GB.

The notebook has no saved outputs, because the data use agreement doesn't allow patient rows to be shared. This repo holds code and summary results only.

## Credits

Data: MIMIC-IV v3.1, Johnson et al., PhysioNet.

I scoped and ran the project, using ChatGPT to brainstorm and debug, and checked each fix against the data. I used Claude to design the report, clean up the notebook for sharing and draft this page. Code is under the MIT License.
