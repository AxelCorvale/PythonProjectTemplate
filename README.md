# My Python Project

A basic Python project template with virtual environment, dependencies and environment configuration.

## Requirements

- Python 3.12+
- pip

## Installation

Clone the repository:

```bash
git clone YOUR_REPOSITORY_URL
cd set3
```

Create a virtual environment:

```bash
python3 -m venv .venv
```

Activate it:

```bash
source .venv/bin/activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

## Configuration

Create your local environment file:

```bash
cp .env.example .env
```

Edit `.env` and provide your configuration values.

## Run

```bash
PYTHONPATH=src python src/my_project/main.py
```

## Tests

```bash
pytest
```