## Mount Everest

1.) Go to [Earth Explorer](http://earthexplorer.usgs.gov/) and type in "Mount Everest" in the _Address/Place_ field. Press _Show_ and then click on the _Mount Everest_ link.

2.) Zoom and pan until the peak fills your window. Click _Use Map_ under the Coordinates tab.

3.) Go to the _Data Sets_ tab and select _SRTM Void Filled_ and _L8 OLI/TIRS_. Next select the _Results_ tab.

4.) View image footprints and download co-located or overlapping SRTM and LandSAT files.

5.) If you have more than one DEM file, stitch them together:
~~~~
gdalwarp n27_e086_3arc_v2.tif n27_e087_3arc_v2.tif n28_e086_3arc_v2.tif n28_e087_3arc_v2.tif dem.tif
~~~~

6.) Untar the LandSAT file and create a color orthoimage.
~~~~
gdal_translate -scale LC81400412013315LGN00_B4.TIF red.tif
gdal_translate -scale LC81400412013315LGN00_B3.TIF green.tif
gdal_translate -scale LC81400412013315LGN00_B2.TIF blue.tif
gdal_merge.py -separate -ot Byte red.tif green.tif blue.tif -o colorRGB.tif
~~~~

7.) Sharpen with panchromatic band using [hsv_merge.py]().
~~~~
gdal_translate -scale LC81400412013315LGN00_B8.TIF gray.tif
gdalwarp -ts 15301 15621 -r bilinear colorRGB.tif colorRGBx2.tif
./hsv_merge.py colorRGBx2.tif gray.tif color.tif
~~~~