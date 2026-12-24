# Machine Failure Prediction

## Project Overview
This project uses machine learning to classify equipment readings as failure or no failure using XGBoost and AWS SageMaker Batch Transform.

## Dataset
- UCI AI4I 2020 Predictive Maintenance Dataset
- 10,000 records
- Licence: CC BY 4.0
- Source: https://doi.org/10.24432/C5HS5C
- Dataset SHA-256: `dc6630cd9b1f0f853922fad78a1b6436570d3f1ec863f1dd5c4340ac56bc8a8e`

## Technologies
- Python 3.10.20
- Pandas and NumPy
- Scikit-learn
- Matplotlib and Seaborn
- Amazon S3
- AWS SageMaker XGBoost

## How to Run
1. Download the project files.
2. Open `ML_Capstone.ipynb` in AWS SageMaker.
3. Install the packages listed in `requirements.txt`.
4. Configure the approved AWS region, S3 bucket and execution role.
5. Follow the notebook steps for data preparation, training, model selection, deployment and testing.
6. Complete the cleanup and export the results.

## Model Information
- Algorithm: XGBoost
- Training and inference instance: ml.m5.large
- Deployment: SageMaker Batch Transform
- Selected threshold: 0.50
- Model version: ai4i-xgb-95b2e7d1ec9b-t50
- Saved model: `artifacts/model.tar.gz`

## Evaluation Results

| Metric | Result |
|---|---:|
| Accuracy | 98.60% |
| Precision | 91.67% |
| Recall | 64.71% |
| F1-score | 75.86% |

## Testing
Six valid cases and four invalid cases were tested successfully. The saved model was recreated and produced matching predictions.

## Limitations
The dataset is synthetic and may not represent real equipment. Batch Transform also takes time to start, making it unsuitable for urgent real-time alerts.

## Cleanup
All Batch Transform jobs were completed and their compute resources were released.
