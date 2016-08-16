##MRO Context Camera (CTX)

TBD


##Ames Stereo Pipeline

Download the orthoimage and DEM for "HiRISE East Mareotis Tholus (Full Sized)" from [here] (http://ti.arc.nasa.gov/tech/asr/intelligent-robotics/ngt/stereo-examples/).

Create a directory called MareotisTholus for the landscape.

Create the elevation layer:

~~~~
landscapefactory -type=elevation -file=HiRISE-E_Mareotis_Tholus-DEM.tif
    -landscape=MareotisTholus -tilesize=128 -missing=-100000 
~~~~

Create the orthoimage layer:

~~~~
landscapefactory -type=grayimage -file=HiRISE-E_Mareotis_Tholus-DRG.tif -landscape=MareotisTholus -tilesize=128
~~~~

Run DERT and open the MareotisTholus landscape

Open the surface and layers view and configure the elevation map layer.
  

[[images/MareotisTholus.tiff]]

