# Python testing

Existing project choices win.

- Run with `pytest` inside the project's virtual environment.
- Use fixtures for setup and `@pytest.mark.parametrize` for many inputs.
- Use `tmp_path` for files and `monkeypatch` for environment variables.
- Compare floats with `pytest.approx`.
- FastAPI: test routes with `TestClient` and swap dependencies with `app.dependency_overrides`.

## Data and ML
- Use small, hand-made data with known answers.
- Test data shapes, column types and missing values.
- Test for leakage: changing future rows must not change features for earlier rows.
- Don't assert exact model scores. Check that the model beats a simple baseline.
