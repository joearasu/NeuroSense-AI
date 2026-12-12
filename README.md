# NeuroSense-AI
NeuroSense AI investigates optional augmentative and alternative communication (AAC) vocabulary suggestions while leaving message confirmation with the user. The ranking experiments used 15,000 synthetic interactions from 30 generated profiles.

**Artefact 1**:

**NeuroSense_Uncertainty.ipynb**

After running the main functions of the program, upload the dataset to obtain the results. 
Which process and compare the models, which generate 88 figures for visualization which are included in PNG and SVG formats, covering:
- Weak/Moderate/Strong model comparisons.
- All feature ablations and the four requested CHP comparisons.
- Per-class recall and 64 aggregate confusion matrices.
- Seed variation and differences between synthetic users.
- Main/pilot/robustness dataset distributions and missingness.
- Log-loss, Brier scores, temperature scaling and XGBoost importance.

**Artefact 2**:

**NeuroSense_Studio.zip**

No installation needed. **Extract the NeuroSense_Studio ZIP** first. Open **NeuroSense.html** in desktop Chrome. The file includes the application, illustrations, typeface, model and aggregate evidence. It works with the internet disconnected. The lock icon on narrow screens opens **Grown-ups**. Enter **12** for the 7 + 5 check. Returning to the board locks the adult area again.

**To run it**

1. Select Want → Drink → Preview.
2. Approve the optional wording or retain the original message.
3. Open Grown-ups and enter 12.
4. Select Show three suggestions and return to the board.
5. Choose Help and confirm it.
6. Open Review to record caregiver disagreement.
7. Open Research to explore predictions, model comparisons and reliability.

**Datasets**

1. **Main_dataset-NeuroSense.csv**

The main experiment includes 30 synthetic users, each with 500 sequential events. Ten profiles belong to each of the Weak, Moderate and Strong simulation conditions. Each event records activity, time, location, topic, preceding selections and one sampled confirmed item.

2. **Pilot_Dataset- NeuroSense AI.csv**

3. A separate pilot of 500 events exercises generator and validation behaviour. The experimental label set contains 15 AAC items.
