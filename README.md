# python-ci-cd-demo

A small Python project demonstrating a CI/CD pipeline with GitHub Actions.

## What it does

On every push and pull request, the pipeline will:

1. Install dependencies
2. Lint the code
3. Run the tests
4. (Optional) Build and deploy on merge to `main`

## Getting started

```bash
# Clone the repo
git clone https://github.com/iterpc-ship-it/python-ci-cd-demo.git
cd python-ci-cd-demo

# Create a virtual environment
python -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt
```

## Running tests

```bash
pytest
```

## Project structure

```
.
├── .github/workflows/   # CI/CD workflow files
├── src/                 # Application code
├── tests/               # Test suite
├── requirements.txt
└── README.md
```

## License

MIT
