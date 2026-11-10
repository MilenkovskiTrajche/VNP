# Lab 2: Flight Delays (data preparation)

Assignment (translated from the course page):

> "Download the archive `assignment.zip`, unzip it, and solve the tasks in `notebook.ipynb`. Upload the completed `notebook.ipynb`."

`notebook.ipynb` in this folder is the **solved** notebook, run from top to bottom with all outputs saved. It needs no internet.

## 1. What the lab is about

The data is a synthetic export of 400 flights that leave Skopje airport (`data/flights.csv`) and a count of the departures per day (`data/daily-flights.csv`). A model that will predict the **arrival delay** is planned for later, but **this lab asks for no model**. It asks for the *preparation* of the data for it: every gap filled for a reason, every unusual value understood, every label turned into numbers and every column on a comparable scale, with **every step learned from the training flights only**.

The most important idea of the lab is **leakage**: anything the preparation learns (a median, a mean, a category share) must come from the training flights only. If it also looks at the test flights, the test no longer measures how the model behaves on flights it has never seen.

## 2. Steps in the faculty lab (Windows)

1. Open **Windows PowerShell ISE**.
2. Run these commands one after another:
   ```powershell
   cd C:\working\VNP
   .\vnp-25-26\Scripts\activate
   python -m ipykernel install --name vnp-25-26
   ```
3. Close PowerShell ISE.
4. Open **Jupyter Notebook**.
5. As the kernel choose **vnp-25-26** (Kernel > Change kernel).
6. Check that the folder `data` is **next to** `notebook.ipynb`, otherwise the cells fail to read the data:
   ```
   VNP/
   ├── notebook.ipynb
   └── data/
       ├── flights.csv
       └── daily-flights.csv
   ```
7. Run the notebook with *Kernel > Restart & Run All*, check that there is no error, and upload `notebook.ipynb`.

If Playwright gives problems (this lab does not use it, but the lab kernel might ask for it), run `pip install playwright` in a cell **without** `!`, then `!python -m playwright install` **with** `!`.

### On your own computer (macOS / Linux)

```bash
cd lab2/05-flight-delays
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
jupyter lab notebook.ipynb        # Restart & Run All

# or without a window:
jupyter nbconvert --to notebook --execute notebook.ipynb --output notebook.ipynb
```

## 3. Files

| Path | What it is |
|---|---|
| `notebook.ipynb` | The solved notebook (the file to upload) |
| `data/flights.csv` | 400 flights, one row each (synthetic, CC0) |
| `data/daily-flights.csv` | Departures per day (synthetic, CC0) |
| `requirements.txt` | Python packages needed |
| `README.md` | This guide |

## 4. The tasks, explained

Words you will meet: **imputation** = filling a missing value; **leakage** = the preparation learning from the test data; **outlier** = a value far from the others (it can be an error or a rare real value).

### Task 1: The Gaps

**1.1 Reading the gaps.** The file writes "no value" as `--`. If `pandas` does not know that, the numeric columns turn into text. `read_csv(..., na_values=["--"])` converts it to `NaN`. Missing values per column: `weather` 19, `block_min` 76, `taxi_out_min` 25, `meal_cost` 56, `arrival_delay` 8.

**1.2 Why are the values missing?** There are three kinds of gaps and the fill depends on the kind:

| Kind | Meaning | Here |
|---|---|---|
| Depends on another column | The gap is related to something we can see | `block_min`: 46% of **charter** flights have none, against ~3% of the others |
| The value does not exist | The gap *is* the answer | `meal_cost` is missing exactly when `catering = none` (56 of 56) |
| No pattern (random) | Nothing explains it | `taxi_out_min`, `weather` |

The notebook decides each case with a table of missing shares (and chi-square / Mann-Whitney p-values).

**1.3 What deleting would cost.** If every flight with any gap were dropped, only **237 of 400** flights (59%) would remain, and the **charter** share would fall from 37% to 24%, because charter flights are the ones missing `block_min`. A biased sample is a good reason not to delete. The only exception is `arrival_delay`: it is the **target**, a guessed target teaches the model the guess, so the 8 flights without it are dropped (392 remain).

### Task 2: The Split and the Fills

**2.1 The test flights.** Flights from 2025-12-01 are the test set (98), the earlier ones are the training set (294). The split is by *time* because the test flights stand in for the future. `X` = all columns except `arrival_delay`, `y` = `arrival_delay`.

**2.2 Filling the gaps** (every value learned from training):

| Column | Fill | Why |
|---|---|---|
| `meal_cost` | 0 | no catering = no cost |
| `taxi_out_min` | median (9 min) | random gaps, skewed column |
| `weather` | most frequent (`clear`) | random gaps, a label |
| `block_min` | median (98.5) as baseline **+ a missing-indicator column** | the absence depends on the carrier, so the absence itself is information |

**2.3 How well a fill recovers the block time.** The block time of 49 known training flights was hidden and filled back in three ways and compared with the truth:

| Fill | Mean error |
|---|---|
| Median | 34.1 min |
| 5 nearest flights (standardized) | 13.9 min |
| Iterative (predict each column from the others) | **6.4 min** |

The iterative fill wins because the block time follows the distance. It is used in the final pipeline.

**2.4 Gaps in time.** `daily-flights.csv` has no row for a day without a record. The notebook makes all 180 days visible (27 are missing), then fills linearly, at most 3 days into a gap and only between two recorded days (`interpolate(limit=3, limit_area="inside")`). 6 days stay missing: the remainder of the longest gap (18-26 August).

### Task 3: Outliers

**3.1 Unusual numbers of seats.** Two classic rules: the IQR rule (outside Q1 − 1.5·IQR, Q3 + 1.5·IQR) flags **16** flights and the 3-sigma rule flags **4**. They disagree because four absurd values (14400-18000) inflate the mean and the standard deviation, which *hides* the 284-348-seat flights from the 3-sigma rule. The quartiles are robust and keep the fence at 270.

**3.2 Error or genuine?** The 12 flights with 284-348 seats are **wide-body** aircraft with 252-316 passengers: genuine, kept. The 4 flights with 14400/17400/18000 seats are narrow-body flights with ~150 passengers: the real values 144/174/180 with two extra zeros, so they are divided by 100 (in `X`, `X_train`, `X_test`).

**3.3 Unusual combinations.** On the standardized distance and block time of the narrow-body training flights, an **Isolation Forest** (how fast random splits isolate a point) and the **Local Outlier Factor** (how much sparser its neighbourhood is than its neighbours') flag 5 flights each (2% contamination, 20 neighbours, seed 2026). **4 are flagged by both**: Istanbul flights with a 190-minute block time for ~520 km (speed ~165 km/h, normal ~495 km/h; the same route usually takes ~74 min). That is a recording error, so the block time is set to missing and refilled, and the flights are kept.

**3.4 Capping the taxi-out time.** Training 1st / 99th percentiles are 3.0 and 29.16 min; 5 test flights are beyond the upper bound. Decision: **do not cap**. The long times are real (clear weather, normal carriers) and the test flights hold even more of them, so capping would delete a real signal. The power transform of 4.2 reduces the tail instead.

### Task 4: Encoding and Scaling

**4.1 Labels as numbers.**
- `departure_slot` is **ordinal** (it has an order): early morning 0, morning 1, afternoon 2, evening 3, night 4.
- Labels without an order (aircraft, carrier, weather, catering) are **one-hot** encoded: 1 column when there are 2 categories, an unseen category gives zeros. They become **11 columns**.
- `destination` has 28 values, so it is **frequency encoded** (its share of the training flights, 0 if unseen). Vienna = **0.1599**.

**4.2 Comparable scales.** Right-skewed columns are transformed by a power: `taxi_out_min` (skew 1.605) with **Box-Cox** (λ ≈ -0.03, skew after 0.003). `departure_delay` (skew 3.05) has zeros, which Box-Cox refuses, so it needs **Yeo-Johnson**. The mild columns use a standard scaler (passengers, distance, block time), a robust scaler (seats) and a min-max scaler (meal cost).

### Task 5: One Pipeline and Leakage

**5.1 One preparation.** All steps are joined in one `ColumnTransformer`, `fit` on the 294 training flights and only `transform` on the 98 test flights. Result: **294 × 21** and **98 × 21**, no missing values.

**5.2 Fitted on all flights (the leak).** Fitting on all flights lets the test flights teach the preparation: Copenhagen and Lisbon (only in the test) get a share of 0 from the honest fit and 0.005 and 0.010 from the leaky one; the taxi-out mean and standard deviation move from 10.04 / 6.22 to 10.54 / 7.50, so the test flights look less spread out (1.36 instead of 1.64) and only **3** instead of **5** lie beyond the 99th percentile. The leak hides exactly the drift that the test is supposed to reveal.

> The task text says "pickup areas" and "waiting time"; this is wording left over from another version of the lab. For these flights they mean the **destinations** and the **taxi-out time**. Likewise, `seats` is listed twice in the column list; the second one means `distance_km`.

**5.3 The decisions.** A table at the end of the notebook lists every decision with its reason.

## 5. Tips for the laboratory test

The test asks for values that your notebook computes, so keep every result visible, run *Restart & Run All* before submitting, and keep the order *split first, then fit*. Random steps use `SEED = 2026`, so a rerun gives the same numbers.
