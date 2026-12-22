# NILM Prototype: UK-DALE House 1

Appliance-level energy disaggregation from a single whole-house power signal.

This notebook estimates the power drawn by individual appliances using only the aggregate household power, and compares four models on the same test period.

## Models

| Model | Approach |
|---|---|
| Mean | Predicts each appliance's average training power at every moment |
| CO | Combinatorial optimisation over power levels learned with K-means (1,152 combinations) |
| Random Forest | 50 trees over seven features built from the aggregate signal |
| Seq2point | 1-D convolutional network over a 99-reading (10-minute) window of the aggregate |

## Results

Mean absolute error on the test period (140,181 rows, 19-29 September 2014), in watts:

| Appliance | Mean | CO | Random Forest | Seq2point |
|---|---|---|---|---|
| Kettle | 24.28 | 15.21 | 7.35 | 7.72 |
| Washing machine | 37.22 | 98.78 | 7.97 | 10.45 |
| Dishwasher | 21.92 | 56.37 | 9.07 | 8.59 |
| Microwave | 26.25 | 13.27 | 7.27 | 10.11 |
| Fridge | 47.37 | 33.10 | 28.87 | 29.01 |

Both learned models reach the project's success measure (MAE at most 0.8 times the baseline) on eight of the nine appliances against the mean baseline.

## Data

UK-DALE, House 1: https://doi.org/10.5286/ukerc.edc.000001

Download the channel files and place them next to the notebook as channel_1.dat, channel_5.dat, channel_10.dat, and so on. The data files are not included in this repository.

## Running

Open nilm_ukdale.ipynb and Run All. The final two cells print the train/validation/test dates and save figure_4_1_kettle.png.

Requirements: pandas, numpy, scikit-learn, torch, matplotlib.
