There are currently three ways of installing _Útil paisagem_, depending on the computer's
operating system. All will create a shortcut to launch it, but the app may still be
launched from the command line if the user wants.

See [Usage](https://github.com/leandroarndt/util-paisagem/wiki/Usage) for post-installation instructions.

## Linux (x86_64)

Download the [latest release](https://github.com/leandroarndt/util-paisagem/releases)'s AppImage, run it and have fun! You may use your favorite AppImage manager to
place a shortcut at you applications menu.

## Windows

1. Access the [latest release](https://github.com/leandroarndt/util-paisagem/releases/latest)
and download the installer (`Util_Paisagem_Installer.exe`).
2. Run the installer and follow the instructions.
3. A shortcut will be created at the start menu. Use this shortcut to run it.

## Other use cases (possibly MacOS)

1. In order to install _Útil paisagem_, first ensure you have [Python 3.13 or higher](https://www.python.org/downloads/) installed.
2. After this, download the [latest release](https://github.com/leandroarndt/util-paisagem/releases/latest)'s compressed source code and decompress it on
the folder of your choice.
3. Run `./install.sh`.
4. Download
[world data](https://github.com/leandroarndt/util-paisagem/raw/refs/heads/main/resources/world_data/GRAY_HR_SR_W.tif)
and place it at the `resources/world_data` directory.
5. It will then appear on your start menu or desktop. Use those shortcuts to run it.

**Attention:** if the install script cannot find your Python executable, pass it as an argument to the script. E.g.:

```./install.sh -p /path/to/python3.13```

## Frequently imagined questions

### 1. I can't install it!

First of all, check if you can use Python on the command line using `python3` (Linux) or `py` (Windows). If not, pass the path to the Python executable to the installer with `./install.sh -p /path/to/python3` (Linux) or `win_install.bat -p c:\path\to\python.exe` (Windows). Of course, use the appropriate path.

If you still cannot install, the following commands on the Útil paisagem folder should help (use the adequate Python executable):

Linux:
```
python3 -m venv .env
source .env/bin/activate
python -m pip install -r requirements.txt
python shortcut.py
```

Windows (using the traditional command line):
```
py -m venv .env
.env\Scritps\activate.bat
python.exe -m pip install -r requirements.txt
python.exe shortcut.py
```

If you still cannot install it, please create an [issue](https://github.com/leandroarndt/util-paisagem/issues/new/choose) providing the output of the above attempts.

### 2. What if I have multiple Python versions on my computer?

You may provide the path to the correct Python version passing it to the installer: `install.sh -p [correct Python here]` or `win_install.bat -p [correct Python here]`.

### 3. How do I upgrade or override an _Útil paisagem_ installation?

Do exactly as in the installation instructions, but first delete the `.env` directory if it
exists — it will be recreated during installation. No information will be lost in the process.
If you used the Windows executable installer, uninstalling and reinstalling it is a good
practice.