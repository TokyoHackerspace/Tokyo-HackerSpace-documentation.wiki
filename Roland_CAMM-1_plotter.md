![](https://github.com/TokyoHackerspace/Tokyo-HackerSpace-documentation/blob/0fcd382d44a9558cb8fca297fe581fc5bff69b0e/Tools/Plotters/CAMM%201%20PNC%201100.jpg)

Tokyo Hacker Space has a Roland CAMM1 PNC-1100 [vinyl cutter](https://en.wikipedia.org/wiki/Vinyl_cutter)/plotter.

## Connectivity
1. Plug in power
2. Connect to your computer. The CAAM1 has both an old parallel and a 25 pin serial port. Note that the serial port needs a crossover adapter in order to work properly. See image below: 25 to 9 pin adapter, crossover adapter, female to male adapter, serial to USB. (Not pictured: USB A to C adapter).
3. We also have a parallel to USB cable, but I couldn't get it working.
![image](https://github.com/TokyoHackerspace/Tokyo-HackerSpace-documentation/assets/3385849/729f7784-e071-405d-959a-5bb8be1c3841)

## Usage
1. The easiest way to use it should be to use the software [Inkcut](https://www.codelv.com/projects/inkcut/). There is also software for Adobe Illustrator or CortelDRAW (see links below).
2. In the device settings, use the following settings:
<img width="765" alt="image" src="https://github.com/TokyoHackerspace/Tokyo-HackerSpace-documentation/assets/3385849/accbf4a7-5d72-4aae-924a-d3c9f2de5bc2">
<img width="765" alt="image" src="https://github.com/TokyoHackerspace/Tokyo-HackerSpace-documentation/assets/3385849/c1f05b07-91b6-419f-bae7-d0d82840f983">
3. Protocol should be HGPL or CAMM-GL
4. There is a default settings set for the PNC-1000 that works properly that can be used, but has a narrower printing bed set than what the PNC-1100 is capable of (23 inches/58 cm)
5. Insert the sheet of paper or roll you would like to print on. Adjust the two wheels to line up with the edges of the sheet. Flip the lever in the back of the device to press the wheels down and hold the paper in place.
![image](https://github.com/TokyoHackerspace/Tokyo-HackerSpace-documentation/assets/3385849/ec8cf9ec-9d66-4179-828d-f18ca3f1c0fe)
6. The device should prompt you to select roll, edge, or piece. Select piece if you've inserted a sheet of paper.
![image](https://github.com/TokyoHackerspace/Tokyo-HackerSpace-documentation/assets/3385849/2f5279c6-f1d4-4845-95c0-73b47d8a80c1)
7. You should now be able to print by loading any SVG into Inkcut and then sending to device.

## Media
* The CAMM1 was primarily designed to cut rolls of vinyl to make stickers. There is a knife included that should work for this purpose.
* The knife may also be removed and pens or markers can be inserted assuming they are the right size. You can tape around pens to make them fit properly. 3D printed inserts can also be used to get them to fit.

## Links
* Old product page: https://www.rolanddga.com/support/products/cutting/camm-1-pnc-1100-24-vinyl-cutter
* Plugin for Adobe Illustrator or CorelDRAW: https://www.rolanddga.com/support/products/software/cutstudio https://exchange.adobe.com/apps/cc/15901
* Linux driver to create HPGL. This could be used to interface directly with the plotter for advanced control: https://pldaniels.com/hpgl-distiller/
* Users Manual (close, but not exact model : https://downloadcenter.rolanddg.com/contents/manuals/CX-24_12_USERS_MANUAL_EN_R6.pdf
* InkCut plugin for InkScape : https://github.com/inkcut/inkcut

