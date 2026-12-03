# Statistical Analysis of Sensorless Drive Diagnosis

An Applied Mathematics for Robotics project exploring motor-current
measurements using Python and Jupyter. The dataset contains 58,509
observations, 48 signal features, and one label column representing
11 operating conditions.

[Open the analysis notebook](sensorless_drive_analysis.ipynb)

## What the notebook covers

- Dataset inspection and missing-value checks
- Descriptive statistics and boxplots
- Pearson correlation and a screen for highly correlated columns
- Linear regression for two pairs of signal features
- 95% confidence intervals for feature means
- Welch’s t-test comparing Feature 0 across two halves of the dataset

## Selected results

| Analysis | Recorded result |
|---|---|
| Missing values | 0 |
| Feature 0 predicting Feature 1 | In-sample R² = 0.3300 |
| Feature 6 predicting Feature 7 | In-sample R² rounds to 1.0000 |
| Welch’s t-test for Feature 0 | p ≈ 0.057, above the 0.05 significance level |

The Welch test splits rows by position. A healthy-versus-faulty
comparison would require groups defined by verified condition labels.
The confidence intervals describe uncertainty in feature means.

## Reproduce the analysis

1. Download the [UCI Sensorless Drive Diagnosis dataset](https://doi.org/10.24432/C5VP5F).
2. Extract `Sensorless_drive_diagnosis.txt` into the same folder as
   `sensorless_drive_analysis.ipynb`.
3. Install the dependencies:

   ```sh
   python -m pip install notebook pandas numpy scipy scikit-learn matplotlib seaborn
   ```

4. Open the notebook in Jupyter and run all cells.
