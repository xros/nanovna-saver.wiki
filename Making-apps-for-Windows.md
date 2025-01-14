It is similar to building for MacOS and Linux. Please study this script [here](https://github.com/NanoVNA-Saver/nanovna-saver/blob/main/build-macos-app.sh) for building for other platforms.

# Prerequisite

## Python3 (>=3.8), PyQT6, Scipy, Numpy, Pyinstaller

### In details

#### Create a Python virtual environment
Create a virtual environment `python -m venv env_3_nanovna` and activate the virtual environment by `cd env_3_nanovna\Scripts && activate.bat`

#### Install the required packages
`pip install -r requirments.txt && pip install pyinstaller`

#### Test run
`python nanovna-saver.py`

#### Build and release for Windows X64
`pyinstaller --onefile -p src -n NanoVNASaver nanovna-saver.py --window --clean  -y -i icon_48x48.ico`

Then go to folder `dist` and run the app **NanoVNASaver.exe**


![Capture](https://github.com/user-attachments/assets/ea0e51e7-bbfc-4edf-beca-495d6d43a923)
