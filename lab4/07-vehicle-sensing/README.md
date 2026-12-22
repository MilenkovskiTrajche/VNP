# Lab 4: Vehicle Sensing (neural networks in PyTorch)

Assignment: download `assignment.zip`, unzip it, solve the tasks in `notebook.ipynb`, upload the completed notebook.

`notebook.ipynb` is the solved notebook, run top to bottom with outputs saved. Data: `data/passes.csv` (3000 synthetic vehicle passes).

| Task | Result |
|---|---|
| 1. Split + baselines | 2100 train / 450 validation / 450 test; validation accuracy 0.3911 (majority), 0.6533 (logistic regression) |
| 2.1 Network | 11 inputs, hidden layers 64 and 24, 4 outputs, 2428 parameters |
| 2.2 Early stopping | epoch 30 restored after 45 epochs; validation loss 0.5736, accuracy 0.7756, macro F1 0.7477 |
| 3. Learning rates | lowest validation loss 0.8662 (0.0001), 0.5736 (0.001), 0.6519 (0.03) |
| 4. Capacity | small network underfits, large overfits (final validation loss 2.4909), regularized overfits less (1.1259) |
| 5. Test | network accuracy 0.7356, macro F1 0.7089; motorcycle recall 0.6531, most often mistaken for car |

Run: `pip install -r requirements.txt`, then open the notebook from this folder. The saved outputs were produced on the CPU with one thread, Python 3.14, PyTorch 2.16.0 and scikit-learn 1.10.0; other versions may change the last decimals.
