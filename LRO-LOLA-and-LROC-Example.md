## Giordano Bruno Crater

1.) Download the following data products:

  [NAC_ROI_GDANOBRUHIA_E360N1028.IMG](http://lroc.sese.asu.edu/data/LRO-L-LROC-5-RDR-V1.0/LROLRC_2001/DATA/BDR/NAC_ROI/GDANOBRUHIA/NAC_ROI_GDANOBRUHIA_E360N1028.IMG)

  [ldem_1024_30n_45n_090_120.img](http://pds-geosciences.wustl.edu/lro/lro-l-lola-3-rdr-v1/lrolol_1xxx/data/lola_gdr/cylindrical/img/ldem_1024_30n_45n_090_120.img)

  [ldem_1024_30n_45n_090_120.lbl](http://pds-geosciences.wustl.edu/lro/lro-l-lola-3-rdr-v1/lrolol_1xxx/data/lola_gdr/cylindrical/img/ldem_1024_30n_45n_090_120.lbl)

2.) Crop the DEM to cover the same physical area as the orthoimage:
~~~~
gdal_translate -mo="AREA_OR_POINT=Point" -strict -a_nodata none -srcwin 11920 8333 2370 1844 ldem_1024_30n_45n_090_120.lbl ldem_1024_30n_45n_090_120_cropped.tif
~~~~

3.) Resample the DEM:
~~~~
gdalwarp -r bilinear -ts 7885 7585 -srcnodata None ldem_1024_30n_45n_090_120_cropped.tif ldem_1024_30n_45n_090_120_DEM.tif
~~~~

4.) Create a landscape directory called GiordanoBrunoCrater.

5.) Create the elevation layer:
~~~~
layerfactory -type=elevation -file=ldem_1024_30n_45n_090_120_DEM.tif -landscape=GiordanoBrunoCrater -tilesize=128 -globe=moon
~~~~

6.) Create the orthoimage layer:
~~~~
layerfactory -type=grayimage -file=NAC_ROI_GDANOBRUHIA_E360N1028.IMG -landscape=GiordanoBrunoCrater -tilesize=512 -globe=moon
~~~~

7.) View the landscape with DERT.
