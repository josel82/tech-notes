# Virtual environment and dependency manager

## UV
[Repository](https://github.com/astral-sh/uv)
### Installation
```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

### Create a new python project
This tool will create a project folder with a virtual environment, dependency file, Git, etc.

```bash
uv init example
```

### Install python package
From the project directory, run:
```bash
uv add ruff
```