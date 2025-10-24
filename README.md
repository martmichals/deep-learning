# deep-learning
Repository for all my notebooks, notes, and experiments as I learn about deep learning.

# Setup

Install [`uv`](https://docs.astral.sh/uv/) to manage your packages.

```bash
pip install uv
```

# Notebooks

Set up kernel for notebooks.

```bash
uv add --dev ipykernel
uv run ipython kernel install --user --env VIRTUAL_ENV $(pwd)/.dl-notebook-venv --name=dl-notebook
```

Spin up jupyter lab.

```bash
uv run --with jupyter jupyter lab
```
