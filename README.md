# Stock-Pricer

LSTM-based stock price prediction using historical data from Yahoo Finance.

## Features

- Fetches real-time stock data via Yahoo Finance API
- LSTM neural network for price prediction
- 100-day and 200-day moving average visualization
- Train/test split with 70/30 ratio
- Trained on GOOGL stock data (2020-present)

## Installation

```bash
pip install -e .
```

Or install dependencies manually:

```bash
pip install jupyter matplotlib numpy pandas scikit-learn tensorflow yfinance
```

## Usage

Open the notebook:

```bash
jupyter notebook Stock-Pricer.ipynb
```

Or in VS Code, open the `.ipynb` file and run cells sequentially.

## Model Architecture

- Input: 100-day price sequence (normalized)
- LSTM layers: 50 → 60 → 80 → 120 units
- Dropout: 0.2 → 0.3 → 0.4 → 0.5
- Output: Single predicted price value
- Total parameters: ~179K

## Files

| File | Description |
|------|-------------|
| `Stock-Pricer.ipynb` | Main notebook with EDA, training, and evaluation |
| `keras_model.keras` | Trained model (Keras format) |
| `keras_model.h5` | Trained model (HDF5 format, legacy) |
| `pyproject.toml` | Project dependencies |
