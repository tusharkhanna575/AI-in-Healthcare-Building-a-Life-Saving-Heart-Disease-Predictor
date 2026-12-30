# Heart disease screening, and why "99% accurate" is a red flag

Estimates heart disease risk from 13 measurements, picks a cut-off suited to screening, and recreates the mistake behind the 99% accuracy often claimed for this dataset.

![Cost at each cut-off, and predicted risk against actual outcomes](assets/result.png)

## Results

- Honest accuracy is about 85%, with an AUC of 0.91 (95% interval 0.88 to 0.94)
- The same model scores anywhere from 72% to 93% depending only on the random split
- Lowering the cut-off from 0.50 to 0.17 cuts missed patients from 29 to 6, for 58 more false alarms
- Repeating the rows gives a fake **100%**, because 99% of test patients were also in training

## What is inside

- 50 test folds per model
- Cut-off derived from the cost of a missed patient
- Calibration check and bootstrapped odds ratios
- Data leakage recreated step by step

## Run it

```bash
git clone https://github.com/tusharkhanna575/AI-in-Healthcare-Building-a-Life-Saving-Heart-Disease-Predictor.git
cd AI-in-Healthcare-Building-a-Life-Saving-Heart-Disease-Predictor
pip install -r requirements.txt
jupyter notebook main.ipynb
```

| File | What it is |
|---|---|
| `main.ipynb` | The full project |
| `heart_cleveland.csv` | Data |
| `heart_logistic.joblib` | Trained model |

## Data

Cleveland part of the UCI Heart Disease collection, 303 patients (Detrano et al., 1989), included.

## Limits

**A learning project, not a medical tool.** 303 patients from one clinic in the 1980s.

---

Day 4 of my [21-Day Gen AI series](https://github.com/tusharkhanna575/21-Day-Gen-AI).
