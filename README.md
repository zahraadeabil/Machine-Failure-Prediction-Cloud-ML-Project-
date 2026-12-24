# Machine Failure Prediction

Source: https://archive.ics.uci.edu/dataset/601/ai4i+2020+predictive+maintenance+dataset
Dataset SHA-256: dc6630cd9b1f0f853922fad78a1b6436570d3f1ec863f1dd5c4340ac56bc8a8e

## Model and actual results
Version: ai4i-xgb-95b2e7d1ec9b-t50
Selected threshold: 0.5
Model SHA-256: 95b2e7d1ec9b65e60bf86a4330ee94e7fc85dca01e221a013c6f102f3a3af213
Training instance: ml.m5.large
Batch instance: ml.m5.large

Validation settings and results:

model,threshold,accuracy,precision_1,recall_1,f1_1,tn,fp,fn,tp,threshold_evaluation_seconds
majority baseline,,0.966,0.0,0.0,0.0,1449,0,51,0,
XGBoost,0.5,0.984,0.8461538461538461,0.6470588235294118,0.7333333333333333,1443,6,18,33,0.0083931300000585
XGBoost,0.3,0.9826666666666668,0.7777777777777778,0.6862745098039216,0.7291666666666666,1439,10,16,35,0.0071059530000638


Held-out deployed results:

model,accuracy,precision_1,recall_1,f1_1,tn,fp,fn,tp
majority baseline,0.966,0.0,0.0,0.0,1449,0,51,0
deployed XGBoost,0.986,0.9166666666666666,0.6470588235294118,0.7586206896551724,1446,3,18,33

