# EV Battery SoC Estimation and Charging Time Prediction

Estimating the State of Charge (SoC) of an EV battery cannot be done by direct measurement. It has to be inferred from voltage, current and temperature. This project uses machine learning and deep learning to estimate SoC accurately, predict the remaining charging time, and flag abnormal charging behaviour.

## Features

- SoC estimation using Linear Regression, Random Forest, XGBoost and LSTM
- Remaining charging time prediction
- Anomaly detection on charging curves using Isolation Forest
- Battery ageing analysis (capacity fade over cycles)
- Model comparison using MAE, RMSE and R²

## Dataset

NASA Li-ion Battery Aging Dataset (Kaggle: `patrickfleith/nasa-battery-dataset`).
Batteries used: B0005, B0006, B0007 (training) and B0018 (testing), at 24°C ambient temperature.

## Methodology

1. **SoC labels**: computed from discharge cycles using coulomb counting (current integrated over time).
2. **Feature engineering**: voltage, current, temperature, rolling averages, dV/dt and cycle number.
3. **Train/test split by battery**: the models are tested on a battery they have never seen, which checks real generalisation.
4. **Models**: Linear Regression, Random Forest, XGBoost, and a 2-layer LSTM with a 20-step window.
5. **Charging time**: Random Forest trained on charge cycles to predict remaining minutes.
6. **Anomaly detection**: Isolation Forest on voltage, current and temperature.

## Results

| Model | MAE | RMSE | R² |
|-------|-----|------|----|
| Linear Regression | - | - | - |
| Random Forest | - | - | - |
| XGBoost | - | - | - |
| LSTM | - | - | - |

(Fill in the values from your notebook output.)

## Tech Stack

Python, Pandas, NumPy, Scikit-learn, XGBoost, TensorFlow/Keras, Matplotlib

## How to Run

1. Open the notebook on Kaggle.
2. Add the input dataset: **NASA Battery Dataset** (patrickfleith).
3. Run all cells in order.

## Project Structure

```
├── ev_soc_estimation.ipynb   # Main notebook
├── README.md
└── models/                   # Saved models (optional)
```

## Future Work

- Deploy the SoC model on an STM32 or edge device
- Integrate with an EV charging station (RFID, billing, overstay penalty)
- Add State of Health (SOH) and remaining useful life prediction

## Author

Aravindraj A N G
