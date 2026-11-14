When running _Útil paisagem_ for the first time, it's advisible to adjust its settings to best suit the user's needs. The fist settings page is essential, though.

# FlightGear settings tab

![Útil paisagem FlightGear settings tab](https://raw.githubusercontent.com/wiki/leandroarndt/util-paisagem/images/util-paisagem-settings.png)

This tab shows settings relative to the FlightGear installation and the directory in which the scenery images should be downloaded to.

The connection information tells _Útil paisagem_ how to reach FlightGear for aircraft following and live scenery download. This is also important so that _Útil paisagem_ knows when those tiles were last used, because this will let it know if it is already possible to clean those tiles to free disk space.

The bottom part shows the FlightGear launch options regarding Útil paisagem.

Settings at this tab:
- **Path to FlightGear data folder:** path at which FlightGear data is stored (should be the same set at the simulator config).
- **Path to scenery imagery:** the folder at which satellite imagery will be downloaded. This should be added to the FlightGear launch options (see configuration at the bottom of this tab).
- **Host:** the computer at which FlightGear is running (defaults to `localhost`, which is the same computer _Útil paisagem_ runs at).
- **Port:** telnet port where FlightGear can be reached. Must be the same at the simulator launch options (see the bottom part of this tab).
- **Interval retrieving aircraft location:** how many seconds to wait before asking FlightGear the aircraft position. Used to follow the aircraft and download the tiles near it.

# Download tab

![Útil paisagem download settings tab](https://raw.githubusercontent.com/wiki/leandroarndt/util-paisagem/images/util-paisagem-settings-download.png)

At the download tab, you can set which image service you want to use.

It also allows setting the radius of region download from the center tile or the aircraft position.

Download size tells how big each image will be when downloaded from the image provider. If the final tile image should be bigger than this setting, the tile will be downloaded in parts and stitched together.

The image file format allows setting "DDS" and "PNG" formats or automatic selection based on the file size. Either options works fine with FlightGear.

The next two settings refer to threaded download. _Maximum simultaneous tiles to download_ speeds up download of tiles with smaller resolutions, while _Maximum simultaneous downloads for each tile_ speeds up downloading of tiles with bigger resolutions or at greater latitudes.

Settings at this tab:
- **Image service:** the provider of satellite imagery.
- **Download radius:** how far a scenery tile should be downloaded from the center of the region (i.e., distance from the aircraft, coordinate or route).
- **Download size:** the size of the image retrieved from the image service. If this is smaller than the final tile image, the tile will be divided in multiple parts and stitched to form the final image file. This affects download only, not the final image. 1024 lines is usually a good choice.
- **Image file format:** format of the image file (DDS or PNG). Defaults to store the smallest file.
- **Maximum simultaneous tiles to download:** how many scenery tiles will be downloaded at the same time. Helps accelerating download.
- **Maximum simultaneous downloads for each tile:** if the final image is bigger than the download size, how many downloads will be carried for each tile simultaneously. Note that the maximum number of simultaneous downloads is the result of multiplying this and the previous setting (48 simultaneous downloads in the sample image).

# Image resolution tab

![Útil paisagem image resolution tab](https://raw.githubusercontent.com/wiki/leandroarndt/util-paisagem/images/util-paisagem-settings-image-resolution.png)

The _Image resolution_ tab determines the final image quality with an approximate meters/pixel resolution based on the final image height. The value to the right determines the maximum distance from the center tile or the aircraft for each resolution setting.

Beware that with great resolutions come big files! The ideal configuration depends on the user
preferences and the capabilities of the computer. If the image is too big (0.85 m/px or 1.5 m/px, for example), it will occupy a lot of space (up to 260 MB for each scenery tile) and use graphics card, motherboard and storage bandwith more. Too small images (13.57 m/px or worse) give worse visual results, but may be acceptable at distance.

The default setting, shown above, downloads 3.39 m/px images up to 8 Km from the region center (the aircraft, points along the route or a coordinate), 6.78 m/px up to 20 Km and 13.57 m/px up to the maximum download radius. This should be good enough for VFR flying even when deviating from the planned route and very good near the planned flight.

Settings at this tab:
- Final image resolution: how many meters of terrain will be stored by each image pixel. The lower the number, the higher the definition and the bigger the file size.
- Maximum range from the center of the download region (right options). If the range exceeds the download radius from the download tab, the download radius will be considered.

# Tile management tab

![Útil paisagem tile management tab](https://raw.githubusercontent.com/wiki/leandroarndt/util-paisagem/images/util-paisagem-settings-tile-management.png)

The first part of this tab defines:

- How old a tile must be for automatic image renewal. E.g.: the default 365 days setting determines that an image downloaded more than 365 days ago will be downloaded again.
- How much time without known use will pass until a tile is automatically downloaded. _Útil paisagem_ will auomatically store information about the last tile usage based on download requirements (either manual download request or aircraft following) and images not used for that amount of time will be automatically deleted.

The second part defines disk usage limits and possible automatical enforcement of this limit (deletion of tiles with the highr unused periods). Manual limit enforcement may also be commanded from the "File" menu. **The default is automatic limit enforcement.**

Settings at this tab:
- **Days until downloading new image for tile:** how many days until a tile image is renewed. Defaults to 365.
- **Days before deleting unused tiles:** how many days until deleting a tile the user has not flown nearby with aircraft following activated or has not requested to download. Defaults to 90.
- **Maximum disk usage in megabytes:** the maximum disk storage used by _Útil paisagem_.
- **Automatically enforce disk usage limit:** wether _Útil paisagem_ should cap disk usage automatically or only under user demand. Tiles with the higher unused periods will be deleted first until the usage limit is reached.

# Interface tab

![Útil paisagem interface tab](https://raw.githubusercontent.com/wiki/leandroarndt/util-paisagem/images/util-paisagem-settings-interface.png)

The last settings tab define how much zoom is needed to display one degree tiles or individual scenery tiles at the application map. This may improve performance and visualization.

Settings at this tab:
- **Maximum latitude and longitude range for 1 degree tiles display:** the maximum amount of degrees shown at the map visualization in order to display 1 degree wide tiles. If _Útil paisagem_ map shows a wider or taller area, it will display 10 degree tiles.
- **Maximum latitude and longitude range for scenery tiles display:** same as above, but for individual scenery tiles.