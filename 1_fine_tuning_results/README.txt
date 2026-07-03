
VEDAZ ASTROLOGY AI - TRAINING DATA EXPORT
=========================================

This folder contains all training data from the fine-tuning process.

FILES:
- training_summary.txt    : Complete summary of training
- training_config.json    : All hyperparameters used
- training_logs_initial.json : Loss values from initial 50 steps
- training_logs_improved.json : Loss values from improved 25 steps  
- loss_history.csv       : Combined loss data (CSV format)

MODEL LOCATION:
The actual model weights are in: vedaz-model-improved.zip
(This should be downloaded separately)

TRAINING ENVIRONMENT:
- Platform: Google Colab (T4 GPU)
- Total Time: ~7 minutes
- RAM Used: ~15GB
