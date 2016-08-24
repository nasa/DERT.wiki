## Grand Canyon

1.) Open the [USGS National Map Viewer](http://viewer.nationalmap.gov/basic/).

2.) Under the _Datasets_ tab select _Elevation Products_, then _1/3 arc-second DEM_ and _IMG_ file format. Next, select _Imagery - 1 meter (NAIP)_.

3.) Go to the map and type in "Grand Canyon National Park" next to _Address/Place_ and press _Go_.

4.) Adjust the map so it covers the area that you want and select _Use Map_ and _Current Extent_.

5.) Select _Find Products_ and a _results_ link should appear for each type of product in the Products tab.

6.) Select _results_ and download each file. For large numbers of files, you can download a list of URLs (.CSV format) and create a download script (using the curl command, for example).  At the time of this writing, the TNM Download Client corrupted the JPEG2000 files.

7.) Unzip the elevation files and mosaic multiple files together (if more than one).
~~~~
gdalwarp imgn36w112_13.img imgn36w113_13.img imgn37w112_13.img imgn37w113_13.img dem.tif
~~~~

8.) Remove the alpha band from the orthoimage files.
~~~~
gdal_translate -mo "AREA_OR_POINT=Point" -b 1 -b 2 -b 3 m_3511101_ne_12_1_20130607_20130819.jp2 m_3511101_ne_12_1_20130607_20130819.tif
~~~~

9.) Mosaic multiple orthoimage files together.

