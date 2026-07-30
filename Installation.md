1. In order to install _Útil paisagem_, first ensure you have [Python 3.13 or higher](https://www.python.org/downloads/) installed.
2. After this, download the [latest release](https://github.com/leandroarndt/util-paisagem/releases/latest) and decompress it on the folder of your choice.
3. Run `install.sh` or `win_install.bat` depending on your operating system.
4. It will then appear on your start menu or desktop. Use those shortcuts to run it.
5. Click "Settings" and configure them approprietly (specially the orthophotos folder and
connection settings).
6. Run FlightGear adding the folder **above** the orthophotos folder as an additional scenery
folder.

**Attention:** if the install script cannot find your Python executable, pass it as an
argument to the script. E.g.: `./install.sh -p /path/to/python3` (Linux) or
`win_install.bat -p c:\path\to\python.exe` (Windows).

See [Usage](https://github.com/leandroarndt/util-paisagem/wiki/Usage) for post-installation instructions.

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

Do exactly as in the installation instructions, but first delete the `.env` directory if it exists — it will be recreated during installation. No information will be lost in the process.