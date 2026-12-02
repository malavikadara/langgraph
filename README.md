# Python Project Setup Using UV

## Introduction

`uv` is a fast Python package and project manager. It helps initialize Python projects, create virtual environments, manage dependencies, and run Python applications.

## 1. Install UV

Install `uv` if it is not already installed.

For macOS/Linux:

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

Verify the installation:

```bash
uv --version
```

## 2. Initialize the Project

```bash
uv init
```

Initializes a new Python project and generates the basic project files.

Common files generated:

- `pyproject.toml` – Contains project metadata and dependency configuration.
- `main.py` – Entry point for the application.
- `.python-version` – Specifies the Python version, if configured.
- `README.md` – Project documentation.

## 3. Create a Virtual Environment

```bash
uv venv
```

Creates a virtual environment named `.venv` inside the project directory.

## 4. Activate the Virtual Environment

For macOS/Linux:

```bash
source .venv/bin/activate
```

For Windows:

```bash
.venv\Scripts\activate
```

Activating the virtual environment ensures that project dependencies are isolated from the system Python environment.

## 5. Manage Dependencies Using requirements.txt

Instead of installing Python modules individually, maintain all required dependencies in a single `requirements.txt` file.

Create a file named `requirements.txt` and add the required modules.

Example:

```txt
fastapi
uvicorn
sqlalchemy
psycopg
pydantic
python-dotenv
```

Install all dependencies together:

```bash
uv add -r requirements.txt
```

This adds the listed dependencies to the project configuration and updates `uv.lock`.

## 6. Install Jupyter Kernel

Install `ipykernel`:

```bash
uv add ipykernel
```

**Purpose:**

`ipykernel` allows you to use your project's Python virtual environment as a kernel in Jupyter Notebook or VS Code.

Register the virtual environment as a Jupyter kernel:

```bash
uv run python -m ipykernel install --user --name=myproject --display-name="Python (myproject)"
```

You can now select `Python (myproject)` as the kernel in Jupyter Notebook or VS Code.

## 7. Run the Application

Run the Python application using:

```bash
uv run main.py
```

Alternatively, if the virtual environment is activated:

```bash
python main.py
```

## 8. Verify Installed Dependencies

To list the installed project dependencies:

```bash
uv pip list
```

To check the dependency tree:

```bash
uv tree
```

## 9. Important UV Commands

| Command | Description |
|---|---|
| `uv init` | Initialize a new Python project |
| `uv venv` | Create a virtual environment |
| `source .venv/bin/activate` | Activate the virtual environment (macOS/Linux) |
| `uv add package_name` | Install and add a dependency |
| `uv add -r requirements.txt` | Add dependencies from requirements file |
| `uv add ipykernel` | Install Jupyter kernel support |
| `uv run main.py` | Execute the Python application |
| `uv pip list` | List installed packages |
| `uv tree` | Display the dependency tree |
| `uv sync` | Synchronize the environment with the lockfile |
| `uv lock` | Update the project lockfile |

ucture
he setup, the project structure 

## Conclusion

Using `uv`, we can manage the complete Python project environment efficiently.

Key benefits:

- Faster package installation.
- Easy virtual environment management.
- Centralized dependency management.
- Reproducible environments using `uv.lock`.
- Jupyter Notebook integration through `ipykernel`.