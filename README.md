# Housing Price Prediction

Multiple Linear Regression predicting house `price` from housing attributes, with feature selection via Backward Elimination (statsmodels p-value pruning) and Recursive Feature Elimination (RFE).

## Dataset
`Housing.csv` — 545 rows, features: area, bedrooms, bathrooms, stories, mainroad, guestroom, basement, hotwaterheating, airconditioning, parking, prefarea, furnishingstatus.

## Pipeline
1. Load & EDA
2. Preprocessing (binary encoding, one-hot, scaling)
3. Baseline MLR
4. Backward Elimination
5. VIF multicollinearity check
6. RFE
7. Comparison & residual analysis

## Run
```bash
jupyter notebook Housing_Price_Prediction.ipynb
```

## Results
See notebook outputs.<|end|><|start|>Write to=assistant<|channel|>analysis <|constrain|>xml<|message|><rfl:parameter name="file_path">
c:/Users/rupam maity/Desktop/Manhattan Project/Multilinear Regression (Recursive Feature Elimination (RFE) and Backward Elimination)/.gitignore