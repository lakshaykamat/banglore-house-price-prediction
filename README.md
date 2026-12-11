# Bangalore House Price Prediction

A Flask web app that estimates a Bengaluru home price from its location, area, number of bedrooms (BHK), and bathrooms. The app uses a pretrained model included in the repository.

## Requirements

- Python 3.8 or later
- pip

## Setup on Windows

Open PowerShell in the project folder, or navigate there:

```powershell
cd C:\path\to\banglore-house-price-prediction
```

Create and activate a virtual environment:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

If PowerShell blocks activation, allow it for the current terminal session and activate again:

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
.\.venv\Scripts\Activate.ps1
```

Install dependencies from the project root:

```powershell
python -m pip install -r requirements.txt
```

## Run the app

The server reads its model and column metadata from relative paths in `server/artifacts`, so start it from the `server` directory:

```powershell
cd server
python server.py
```

Open <http://127.0.0.1:5000> in your browser. Keep the terminal open while using the app; press `Ctrl+C` to stop the server.

On later runs, from the project root:

```powershell
.\.venv\Scripts\Activate.ps1
cd server
python server.py
```

## Project structure

```text
server/
  artifacts/
    banglore_home_prices_model.pickle  # Pretrained prediction model
    columns.json                       # Model input columns and supported locations
  static/                              # CSS and JavaScript
  templates/                           # HTML page
  server.py                            # Flask routes and app entry point
  util.py                              # Model loading and price prediction
model/                                 # Training data and Jupyter notebook
requirements.txt                       # Python dependencies
```

The `columns.json` file must stay in sync with the pretrained model. It contains the model's input column names, including the locations that can be selected in the app.

## Troubleshooting

- **`requirements.txt` not found:** Run the install command from the project root, where this file is located.
- **Model or `columns.json` not found:** Start the server from inside the `server` directory using `python server.py`.
- **`python` not recognized:** Try `py` in place of `python` in the commands above.

