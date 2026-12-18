This is our STA 370 final project. We compared how well different models classify colorectal tissue images from the PathMNIST dataset (9 tissue types).

## Files

- `STA_370_Final_paper-2.pdf` is our final paper
- `feature_engineering.ipynb` pulls features out of the images
- `random_forest.ipynb` trains and tunes the Random Forest
- `xgboost.ipynb` trains and tunes XGBoost
- `cnn.ipynb` trains the CNN on the raw images
- `results.ipynb` refits the final Random Forest and XGBoost, loads the CNN's saved predictions, and compares all three models on the validation and test sets 
