_There's no use of a Moonlight glow...._  
_Or the Peaks where Winter Snows...._  
_What's the use of the waves that will break in the cool of the evening...._  
_What is the Evening?_  
_Without you..._  
_It's Nothing._  
(Tom Jobim and Aloysio de Oliveira, [Useless landscape](https://www.youtube.com/watch?v=dzjH5P2J10E))

And "you", in a flight simulator, is a photo scenery. This project is dedicated to put the player inside a FlightGear airplane with an as useful landscape as possible.

# Why a new photoscenery tool?
Julia Photoscenary often gets errors while retrieving images and simply can't deal with them well enough, leaving a black square at the ground. There is also a Python tool which can statically create photographic scenery for FlightGear, but not automated enough. _Útil paisagem_ is supposed to deal with it in a nicer, user-friendly way. And a graphical user interface, of course.

## Design goals
_Útil paisagem_ goals are:
* Download scenery and put it as a DDS image into a user-definable folder.
* Deal with download errors in either of these ways:
  1. Trying to download at a smaller resolution.
  2. Trying to download a wider area and cropping the image.
  3. Using a neighboring image, which is not good, but is better than having a black square.
* Automatically remove old, unused scenery, or at user request.
* Have a useful GUI.

A more complete list is available [here](Development-targets).