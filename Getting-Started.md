# ⚒️ Installation

## Linux UNIX, Windows and Mac OS versions
`iPhyloGeo++` is available as a Python script.

**1. Clone the repository**
```sh
git clone https://github.com/tahiri-lab/iPhyloGeo_plus_plus.git
cd iPhyloGeo_plus_plus
```

**2. Set Up a Virtual Environment**
```sh
python3 -m venv iPhyloGeo++_env   # Use only `python` instead of `python3` if it doesn't work

# Linux
source iPhyloGeo++_env/bin/activate  

# Windows 
iPhyloGeo++_env\Scripts\activate
```

**3. Install Dependencies**
```sh
pip install -r requirements.txt
```

**4. Install Development Dependencies(Optional)**
```sh
pip install -r dev-requirements.txt
```

**5. Set Up Pre-commit Hooks(Optional)**
```sh
pre-commit install
```

**6. Run the Application**
```sh
python3 main.py
```
