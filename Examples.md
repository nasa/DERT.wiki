##MRO Context Camera (CTX)

TBD


***


##Ames Stereo Pipeline

1.) Download the orthoimage and DEM for "HiRISE East Mareotis Tholus (Full Sized)" from [here] (http://ti.arc.nasa.gov/tech/asr/intelligent-robotics/ngt/stereo-examples/).

2.) Create a directory called MareotisTholus for the landscape.

3.) Create the elevation layer:

~~~~
landscapefactory -type=elevation -file=HiRISE-E_Mareotis_Tholus-DEM.tif
    -landscape=MareotisTholus -tilesize=128 -missing=-100000 
~~~~

4.) Create the orthoimage layer:

~~~~
landscapefactory -type=grayimage -file=HiRISE-E_Mareotis_Tholus-DRG.tif
    -landscape=MareotisTholus -tilesize=128
~~~~

5.) Run DERT and open the MareotisTholus landscape

6.) Open the surface and layers view and configure the elevation map layer.
  



Result
[[images/MareotisTholus.tiff]]

