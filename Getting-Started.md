# ⚒️ Installation

## Linux UNIX, Windows and Mac OS versions
`iPhyloGeo++` is available as a Python script.

## 1. Clone the repository

```sh
git clone https://github.com/tahiri-lab/iPhyloGeo_plus_plus.git
cd iPhyloGeo_plus_plus
```

## 2. Install Poetry

Refer to the official installation guide [here](https://python-poetry.org/docs/#installation)

### Install with the [official installer](https://python-poetry.org/docs/#installing-with-the-official-installer)

#### Windows:

```ps
(Invoke-WebRequest -Uri https://install.python-poetry.org -UseBasicParsing).Content | py -
```

#### Linux:

```sh
curl -sSL https://install.python-poetry.org | python3 -
```

### Install with `pipx`

```sh
pipx install poetry
```

## 3. Install the dependencies

Once `Poetry` installed, you can install the project's dependencies.
Go in the project directory and run the commands

```sh
# This will ensure that the virtual env will be created in the project directory
poetry config virtualenvs.in-project true

# Install the dependencies
poetry install
```

## 4. Run the Application

Once Poetry installed with the project's dependencies, you can activate the virtual env or run directly with poetry.

```sh
# Using the "vanilla" python way.

# Windows
./.venv/Scripts/activate

# Linux
source .venv/bin/activate 

# Using Poetry
iex (poetry env activate)

# Alternatively, you can run the script directly without activating the venv.
poetry run python ./scripts/main.py
```


## 5. Set Up Pre-commit Hooks(Optional)**
```sh
pre-commit install
```

