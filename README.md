# Battery-Life-Prediction

I wanted to know if I could predict cycle life with only the first 100 cycles, before the cell even starts to degrade.<br>
In a factory you can't wait 4 months to know if a cell is good. You need to know early.

## Data
Severson et al., 2019 - 140 LFP / graphite cells, 3 batches.<br>
Download the Severson dataset and place these 3 files in `data/`:<br>
- `2017-05-12_batchdata_updated_struct_errorcorrect.mat` (Batch 1)<br>
- `2017-06-30_batchdata_updated_struct_errorcorrect.mat` (Batch 2)<br>
- `2018-04-12_batchdata_updated_struct_errorcorrect.mat` (Batch 3)<br>
The .mat file is not a table. It's a bunch of references. I opened it with h5py and found:

• summary has QDischarge per cycle, easy<br>
• cycles has Qdlin, 1000 points per cycle on a Vdlin grid from 3.5V to 2.0V, hard<br>
• cycle_life is not a number, it's a reference you have to resolve

## What I did
• Feature: ΔQ 100-10 = Qdlin(100) - Qdlin(10). Then I summarized it into 6 numbers per cell: min, max, mean, std, median, var.<br>
• Cleaning: Started with 140 cells. 2 cells in Batch 3 had NaN cycle life because they never hit 80% SOH. Removed them. Left 138 cells, life from 148 to 1935 cycles.<br>
• Model: RandomForestRegressor, 100 trees. Train 110 / Test 28.<br>
No fancy model. If ΔQ doesn't predict life, a fancy model won't save you.

## Result

Test set, 28 cells:<br>
• MAE: 78.6 cycles<br>
• R<sup>2</sup>: 0.79

Most important feature was var of ΔQ. What matters is not just how much it drops, but how spread out the drop is.<br>
Each point in the plot is one cell. No averaged data.

## Files

| File | What it does |
| --- | --- | 
| battery-life-prediction.ipynb | From .mat to ΔQ to Random Forest, predicted vs real plot | 
| true_vs_predicted.png | True vs predicted, 28 test cells | 
| requirements.txt | pandas, numpy, scikit-learn, matplotlib, h5py, Jupyter | 

## How to run
```bash
pip install -r requirements.txt
jupyter notebook battery-life-prediction.ipynb
```
