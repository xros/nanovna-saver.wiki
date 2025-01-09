Words in short,

I demonstrate that I built apps for macOS using a M1 MacBook Pro running on macOS 15.2

I built apps for both AMD64 cpus and ARM64 cpus running macOS.

# Prerequisite
- The `python3.9` which comes with macOS 15.2 is too old for some packages needed for project nanovna-saver. So you NEED to install `python3.10+` from <https://www.python.org/downloads/macos/> manually. Choose the universal binaries. If you installed arm64 `Python` using homebrew, please don't use it for building packages for x86_64 platforms! The `Python` program will be installed to path `/usr/local/bin/python3`

Make sure the Python interpreter is ready for multiple architectures
```text
~ file /usr/local/bin/python3
/usr/local/bin/python3: Mach-O universal binary with 2 architectures: [x86_64:Mach-O 64-bit executable x86_64] [arm64:Mach-O 64-bit executable arm64]
/usr/local/bin/python3 (for architecture x86_64):       Mach-O 64-bit executable x86_64
/usr/local/bin/python3 (for architecture arm64):        Mach-O 64-bit executable arm64
```


# Building apps

## For macOS running on X86_64 cpu (Intel)
**Use bash in macOS** important

Get into i386 mode `env /usr/bin/arch -x86_64 /bin/bash --login`

Make a virtual environment `/usr/local/bin/python3 -m venv env_313_x86_64_macos`

## For macOS running on ARM64 cpu (Apple Silicon M chips)

Get into arm64 mode `env /usr/bin/arch -arm64 /bin/bash --login`

Make a virtual environment `/usr/local/bin/python3 -m venv env_313_arm64_macos`

## Activate the Python virtual environment

Then activate the python virtual env, `. env_313_x86_64_macos/bin/activate` or `. env_313_arm64_macos/bin/activate`

## Install the packages

`pip install -r requirements.txt`

## Test run
`python nanovna-saver.py`

## Build the apps

Please refer to this page <https://github.com/NanoVNA-Saver/nanovna-saver/blob/main/build-macos-app.sh>

Basically you can follow this step, but my shorter version is like this and you don't need to re-install and remove the python VM again and again!

```bash
# [important] fix the building bugs for bad compatibilities of python codes in nanovna-saver project
cd nanovna-saver && touch __init__.py

# install required dependencies (pyqt libs must be installed on the system)
python3 -m pip install pip==24.2 setuptools==75.2.0
pip install PyInstaller==6.11.0

pyinstaller --onedir -p src -n NanoVNASaver nanovna-saver.py --window --clean  -y -i icon_48x48.icns
tar -C dist -zcf ./dist/NanoVNASaver.app-`uname -m`.tar.gz  NanoVNASaver.app
```

Then you will find the app for macOS in folder `./dist/NanoVNASaver.app`

Switch to different virtual environment for building apps for arm64 and x86_64 macOS.
![Xnip2025-01-09_17-17-16](https://github.com/user-attachments/assets/401e1d15-8e30-4f4e-9bc5-298ef64ab706)

Tested on M1 MacBook Pro
![Xnip2025-01-09_17-39-15](https://github.com/user-attachments/assets/7d725338-a443-4313-a82c-e0f618840f95)

