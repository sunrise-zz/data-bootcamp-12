# CLAUDE.md

This file provides guidance for AI assistants working in this repository.

## Project Overview

This is a **data science bootcamp learning project** (`data-bootcamp-12`) created by `sunrise-zz`. It is a mixed-language project combining Python and R, configured for development on Replit and deployment to Google Cloud Run.

The repository is in early/learning stages and contains foundational examples rather than a production application.

## Repository Structure

```
data-bootcamp-12/
├── main.py                         # Python entry point
├── pyproject.toml                  # Python project config (uv package manager)
├── uv.lock                         # Dependency lock file
├── .gitignore                      # Standard Python gitignore
├── .replit                         # Replit environment configuration
├── generated-icon.png              # Auto-generated project icon
├── Air Cooled Water Chiller.pdf    # Uploaded reference PDF
├── pdf/
│   └── README.md                   # Placeholder doc for pdf directory
└── project/
    └── data-transformation.r       # R data transformation example
```

## Languages and Tooling

### Python
- **Version**: 3.11+
- **Package manager**: [`uv`](https://github.com/astral-sh/uv) (modern, fast Python package manager)
- **Project config**: `pyproject.toml` (PEP 518)
- **Current dependencies**: None

### R
- **Style**: Tidyverse conventions using `dplyr` and the pipe operator (`%>%`)
- **Location**: `project/` directory

## Development Environment

This project is configured for **Replit**:
- Nix channel: `stable-25_05`
- Runtime: Python 3.11
- Entry point: `python3 main.py`
- Deployment target: Google Cloud Run

### Running the Project

```bash
# Run the main Python entry point
python3 main.py

# Install dependencies (if any are added)
uv sync
```

## Key Files

### `main.py`
The primary Python entry point. Currently minimal/placeholder. All significant Python logic should be added here or imported from modules alongside it.

### `project/data-transformation.r`
An R script demonstrating a tidyverse data pipeline:
- Loads `dplyr`
- Selects columns: `id`, `name`, `city`, `spending`
- Filters for rows where `city == "bkk"` (Bangkok)

Note: The script currently contains a typo (`library(dplyt)` instead of `library(dplyr)`).

### `pyproject.toml`
Defines the Python package metadata and dependency constraints. Use `uv add <package>` to add new dependencies.

## Conventions

- **File naming**: kebab-case for non-Python files (e.g., `data-transformation.r`)
- **Python**: Standard PEP 8 conventions expected
- **R**: Tidyverse style with `%>%` pipe operator
- **Documentation**: Markdown (`.md`) files for all docs

## Testing

No tests are currently implemented. The `.replit` config specifies `python3` as the unit test language. When adding tests:
- Use `pytest` as the test framework
- Place tests in a `tests/` directory
- Name test files `test_*.py`

## Dependency Management

Use `uv` to manage Python dependencies:

```bash
uv add <package>       # Add a dependency
uv remove <package>    # Remove a dependency
uv sync                # Install all dependencies from lock file
uv run python main.py  # Run script in the uv-managed environment
```

Do **not** use `pip install` directly — always go through `uv` to keep `uv.lock` in sync.

## Git Workflow

- **Default branch**: `main`
- **Working branch**: Create feature branches for changes
- Commit messages in the repository follow simple imperative style (e.g., "add X function", "Create Y file")

## CI/CD

No CI/CD pipeline is configured. Deployment is manual via Replit to Google Cloud Run.
