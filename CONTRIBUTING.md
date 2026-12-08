# Contributing

Thank you for your interest in improving the Flight Delay Prediction System.

## Development Setup

1. Create and activate a virtual environment.
2. Install dependencies:

   ```bash
   pip install -r requirements.txt
   ```

3. Place the BTS source file at `data/raw/T_ONTIME_REPORTING.csv`.
4. Run the pipeline:

   ```bash
   python main.py
   ```

## Making Changes

- Keep data, feature, model, database, inference, and application responsibilities separated.
- Update model artifacts and evaluation outputs whenever training behavior changes.
- Do not commit raw datasets, virtual environments, generated databases, or model binaries.
- Update the README and relevant documentation for user-visible or setup changes.
- Preserve the arrival-delay target definition: `ARR_DEL15 == 1` means 15 minutes or more late.

## Validation

Before submitting a change:

- Run the preprocessing, training, optimization, and evaluation stages.
- Launch the application and test prediction, history, and performance pages.
- Confirm no placeholders or placeholder values remain in user-facing documentation.
