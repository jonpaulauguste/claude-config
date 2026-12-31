# Python

Existing project choices win. These are defaults for new code.

## Tools
- Work inside a virtual environment (`.venv`). Never install packages globally.
- Declare dependencies in `pyproject.toml`.
- Test with `pytest`. Lint and format with `ruff`.

## Practices
- Add type hints to function signatures.
- Use `pathlib` for paths and `logging` instead of `print` in application code.
- Catch specific exceptions. No bare `except:`.
- Never use a mutable default argument.

## APIs (FastAPI)
- Define request and response models with Pydantic.
- Keep route functions thin and put logic in services.

## Data and ML
- Split data before fitting anything. For time-based data, split by time.
- Never train on information that wouldn't exist at prediction time.
- Set random seeds and compare every model against a simple baseline.
