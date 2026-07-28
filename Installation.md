1. In order to install _Útil paisagem_, first ensure you have [Python 3.13 or higher](https://www.python.org/downloads/) installed.
2. After this, download the [latest release](https://github.com/leandroarndt/util-paisagem/releases/latest) and decompress it on the folder of your choice.
3. Run `install.sh` or `win_install.bat` depending on your operating system.
4. It will then appear on your start menu or desktop. Use those shortcuts to run it.
connection settings).
5. Click "Settings" and configure them approprietly (specially the orthophotos folder and
connection settings).
6. Run FlightGear adding the folder **above** the orthophotos folder as an additional scenery
folder.

See [Usage](https://github.com/leandroarndt/util-paisagem/wiki/Usage) for post-installation instructions.

## Frequently imagined questions

### 1. What if I have multiple Python versions on my computer?

You may provide the path to the correct Python version passing it to the installer: `install.sh -p [correct Python here]` or `win_install.bat -p [correct Python here]`.

### 2. How do I upgrade or override an _Útil paisagem_ installation?

Do exactly as in the installation instructions, but first delete the `.env` directory if it exists — it will be recreated during installation. No information will be lost in the process.