# ⚒️ Installation on MAC only 

# iPhyloGeo++ Installation and Running Guide

This guide explains how to set up and run the **iPhyloGeo++** application on macOS using Python 3.11, Poetry, and other required dependencies.

---

## 1. Clone the Repository
First, clone the GitHub repository to your local machine:

```bash
git clone https://github.com/tahirilab/iPhyloGeo_plus_plus.git
cd iPhyloGeo_plus_plus

This will create a folder iPhyloGeo_plus_plus with all the project files.
```

## 2. Install Python 3.11
```sh
# 2.1: Install Homebrew (if not already installed)

Homebrew is a package manager for macOS that simplifies software installation:

/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

You may need to follow the on-screen instructions after running this command.

# 2.2: Install Python 3.11

brew install python@3.11
```

## 3. Install Poetry using Brew

```sh
brew install poetry
```

## 4. Force Poetry to Use Python 3.11

Make sure your project environment uses Python 3.11:
```sh
poetry env use python3.11
```

## 5. Install GhostScript using Brew

```sh
brew install ghostscript
```

## 6. Install the dependencies

Once `Poetry` installed, you can install the project's dependencies.
Go in the project directory and run the commands

```sh
# This will ensure that the virtual env will be created in the project directory
poetry config virtualenvs.in-project true

# Install the dependencies

poetry install
```

## 7. Run the Application**

Finally, you can run the application using Poetry:

```sh
poetry run python ./scripts/main.py
```