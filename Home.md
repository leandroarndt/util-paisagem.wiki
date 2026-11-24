_There's no use of a Moonlight glow...._  
_Or the Peaks where Winter Snows...._  
_What's the use of the waves that will break in the cool of the evening...._  
_What is the Evening?_  
_Without you..._  
_It's Nothing._  
(Tom Jobim and Aloysio de Oliveira, [Useless landscape](https://www.youtube.com/watch?v=dzjH5P2J10E))

And "you", in a flight simulator, is a photo scenery. This project is dedicated to put the player inside a FlightGear airplane with an as useful landscape as possible.

![Parque Estadual de Vila Velha](images/Screenshots/Parque%20Estadual%20de%20Vila%20Velha%20-%20SBPG.png)
Parque Estadual de Vila Velha (Ponta Grossa, Brazil) photoscenery in FlightGear with Útil paisagem

## Why a new photoscenery tool?
Julia Photoscenary often gets errors while retrieving images and simply can't deal with them
well enough, leaving a black square at the ground. There is also a Python tool which can
statically create photographic scenery for FlightGear, but not automated enough.
_Útil paisagem_ is supposed to deal with photoscenery and solve download problems in a nice,
user-friendly way. And with a graphical user interface, of course.

![Route in Útil paisagem](images/util-paisagem-route.png)
Route downloading in Útil paisagem

## Installing _Útil paisagem_

There are currently three ways of installing _Útil paisagem_, depending on the computer's
operating system. All will create a shortcut to launch it, but the app may still be
launched from the command line if the user wants.
Read more on [installation](https://github.com/leandroarndt/util-paisagem/wiki/Installation).

### Linux (x86_64)

Download the [latest release](https://github.com/leandroarndt/util-paisagem/releases)'s AppImage, run it and have fun! You may use your favorite AppImage manager to
place a shortcut at you applications menu.

### Windows

1. Access the [latest release](https://github.com/leandroarndt/util-paisagem/releases/latest)
and download the installer (`Util_Paisagem_Installer.exe`).
2. Run the installer and follow the instructions.
3. A shortcut will be created at the start menu. Use this shortcut to run it.

### Other use cases (possibly MacOS)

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

## After take-off checklist

1. Launch _Útil paisagem_.
1. Click "Settings" and configure them approprietly (specially the images scenery folder and
connection settings).
3. Download the scenery of your preference (preferably before launching FlightGear).
4. Run FlightGear adding the configured folder as an additional scenery folder.

Read more on [usage](Usage) and [settings](Settings).

![SBCT photoscenery](images/Screenshots/SBCT.png)
SBCT photoscenery in FlightGear with Útil paisagem

## Design goals
_Útil paisagem_ goals are:
* Download scenery and put it as a DDS image into a user-definable folder.
* Deal with download errors.
* Automatically remove old, unused scenery, or at user request.
* Have a useful GUI.

A more complete list is available [here](Development-targets).