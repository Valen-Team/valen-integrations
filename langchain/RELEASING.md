# Release and maintain

Use Python 3.12 from the repository root:

```sh
python scripts/build_shared.py --check
python -m pip install -r dify/requirements.txt -e './langchain[test]'
python -m pytest tests coze/tests
python -m build langchain --outdir artifacts/langchain
python -m twine check artifacts/langchain/*
```

Install the wheel outside the checkout and run the included example against your configured endpoint. Releases publish through GitHub Actions (`.github/workflows/release.yml`) in the `valen` environment (`PYPI_API_TOKEN`): after the source commit is approved on `main`, push a matching `langchain-v<version>` tag. Keep registry credentials in the protected GitHub environment and outside the repository.

After publishing, install the exact version from the public PyPI index in a clean environment, import the public classes, and run a sample judgment. Keep the question set and threshold configuration with the application.

For upgrades, update the package version and User-Agent together and regenerate shared code. Run the application's sample workflow before deploying. Roll back by reinstalling the previous pinned version and restoring its question configuration.
