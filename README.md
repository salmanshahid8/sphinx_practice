# sphinx_practice
This is a practice repo for auto documenting a python project using sphinx

## Installation

```bash
# In the project root directory
uv init --bare
uv add sphinx
```
## Usage

```bash
# In the project root directory
mkdir docs
cd docs
uv run sphinx-quickstart
```
This will create a `docs` directory with the necessary files for sphinx documentation. You can then edit the `index.rst` file to add your documentation content. To build the documentation, run:
