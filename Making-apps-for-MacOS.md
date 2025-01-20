Recent nanovna-saver project made some changes. Please read the full article to the end.
----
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
# [important] fix the building bugs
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


----

updated after 20th Jan 2025

The recent nanovna-saver project changed its Python package mananger from `pip` to `uv`. `uv` will only create its virtual enviroment for 1 time after `uv sync` in folder `.env` which is not okay for building packages for arm64 macOS and x86_64 macOS on 1 Apple Silicon Computer.

So here is the solution. 

# 1-Manually remove the .env enviroment everytime you change architecture

This is not cool. It wastes Internet and wastes hard disk. But it works.

Based on doc <https://github.com/NanoVNA-Saver/nanovna-saver/blob/main/docs/DEVELOPMENT.md>

# Building apps

## For macOS running on X86_64 cpu (Intel)
**Use bash in macOS** important

Get into x86_64 mode `env /usr/bin/arch -x86_64 /bin/bash --login`

Make a virtual environment `/usr/local/bin/python3 -m venv env_313_x86_64_macos`

## For macOS running on ARM64 cpu (Apple Silicon M chips)

Get into arm64 mode `env /usr/bin/arch -arm64 /bin/bash --login`

Make a virtual environment `/usr/local/bin/python3 -m venv env_313_arm64_macos`

## Activate the Python virtual environment

Then activate the python virtual env, `. env_313_x86_64_macos/bin/activate` or `. env_313_arm64_macos/bin/activate`

## Install uv

`pip install uv`

## Create Python Virtual Environment at different path using uv

`uv sync` , then it will create a Python virtual enviroment under folder `.env`

`uv run NanoVNASaver` will run the app from script

Execute `uv run task build-pkg-macos` to get `dist/NanoVNASaver.app*.exe` file.

### **Changing to another architecture, such as from arm64 to x86_64**

- Delete the virtual enviroment at path `.env` manually then get into x86_64 mode as above
- Re-do the process above

# 2-Manually pre-define the virtual enviroment everytime you change architecture

Based on the doc:  <https://docs.astral.sh/uv/pip/environments/#discovery-of-python-environments>  and the issue here <https://github.com/astral-sh/uv/issues/7778#issuecomment-2564379234> , said from `uv` project **there's not a way to define multiple persistent environments.** 