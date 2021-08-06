SatDump has the ability to generate false color composites from GOES-N (13, 14, 15) imagery.  
This process uses the visible channel and IR channel 4.  

Huge thanks to @eswnl for his LUT!

## Example imagery

GOES-13 (EWS-G1) Full Disk  
[[/images/g13_fulldisk.png|GOES-13 (EWS-G1) Full disk]]

GOES-15 CONUS Scan  
[[/images/g15_conus.png|GOES-15 CONUS Scan]]

## Setting it up

This process utilizes @eswnl's FengYun-2x S-VISSR LUT.  As I do not have explicit permission to include it as of now, you have to drop it into your resources folder manually.  

Download the file LUT_FY-2G_20.bmp from this repository https://github.com/eswnl/FY-2x_CLUT, and convert it to a .png named lut.png.   

**DO NOT just rename the file to lut.png. This will NOT work and cause SatDump to crash. Convert it to PNG with Gimp, ffmpeg, or any other software**  

Then, drop this lut.png in resources/goes/gvar/lut.png. Your resources directory on Windows will be alongside .exes files, on Linux it will be under either /usr/share/satdump/ or /usr/local/share/satdump.

## How it works

Generating a decent false color composites when you are only working with Visible and limited IR channels is not too easy.  
This composite is generated using the following steps :  
- Apply some curve correction on Channel 1, making things brighter and adding contrast
- Run Channel 1 and 4 through the LUT
- Apply some contrast / brightness correction on the result
- Apply some hue shifting to make colors look slightly more natural and add some green