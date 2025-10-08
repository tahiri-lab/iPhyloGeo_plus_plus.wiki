# 1. Clone the repository sur Windows

```sh
git clone https://github.com/tahiri-lab/iPhyloGeo_plus_plus.git
cd iPhyloGeo_plus_plus
```
# 2. Install Poetry

Refer to the official installation guide [here](https://python-poetry.org/docs/#installation)

### Install with the [official installer](https://python-poetry.org/docs/#installing-with-the-official-installer)

```ps
   pip install poetry
```
*  Verify the installation with:
```ps
   poetry --version
```
# 3. Install GhostScript

### [Download the installer](https://www.ghostscript.com/releases/gsdnld.html)

Download the AGPL Release for your desired OS.
### Configuration after installation
  
After installing GhostScript:

1. Locate the **bin folder** in the installation directory.  
   - Example path: `C:\Program Files (x86)\gs\gs10.04.0\bin`

2. Add this path to the Windows environment variable PATH:  
   - Open **System Properties** → **Advanced system settings** → **Environment Variables**  
   - Edit the **PATH** variable and add the path to the bin folder  
   - Save and close

3. Once this step is completed, GhostScript will be recognized by the system.


# 4. Install the dependencies

Once `Poetry` installed, you can install the project's dependencies.
Go in the project directory and run the commands

```sh
# This will ensure that the virtual env will be created in the project directory
poetry config virtualenvs.in-project true

# Install the dependencies
poetry install
```

# 5. Run the application

To run the project, you need to be in the cloned project folder and double-click the `start.bat` file,
or from the terminal, run:  `.\start.bat`
