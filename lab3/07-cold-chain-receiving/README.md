# Lab 3: Cold-Chain Receiving (trees, forests, boosting)

Assignment: download `assignment.zip`, unzip it, solve the tasks in `notebook.ipynb`, upload the completed notebook.

`notebook.ipynb` is the solved notebook, run top to bottom with outputs saved. Data: `data/shipments.csv` (1500 synthetic shipments).

| Task | Result |
|---|---|
| 1. Split + baseline | 1125 train / 375 test, baseline AP 0.2276 |
| 2.1 Root splits | `minutes_above_limit <= 25` is better (Gini 0.2847, entropy reduction 0.1379) |
| 2.2 Pruning | alpha 0.004416, 196 leaves pruned to 3; nested CV AP 0.5254 vs full tree 0.3157 |
| 3 Forests | random forest AP 0.6193, OOB error 0.1760, CV error 0.1769 |
| 4.1 Boosting | best rounds 50 (lr 0.05) and 47 (lr 0.18); random forest selected (AP 0.6193) |
| 4.2 Final | ROC AUC 0.8179; threshold 0.50 catches 37 (21 false alarms), 0.30 catches 61 (44 false alarms) |
| 5 Regression | RMSE tree 3.244, forest 2.817, difference 0.427 minutes |

Run: `pip install -r requirements.txt`, then open the notebook from this folder.
