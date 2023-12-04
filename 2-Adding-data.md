<!-- WIKIDOC PDFONLY
<h1 class="breakbefore">###_WIKIDOC_TITLE_###</h1>
WIKIDOC PDFONLY -->

## Loading a floor map
<img src="https://github.com/EllenWasbo/Shield_NM_CT/blob/main/src/Shield_NM_CT/icons/floorPlan.png?raw=true" height="30px" /><br>
By default a mesh-grid is loaded to the software. This can be used, but you would may also load your floorplan  to easily draw your sources, walls and defined ares on top of this.
The floorplan should be either a jpg or png image. Often you have a pdf for you floorplan, then take a print screen of the area of interest. If you know that you will need to change this image
later (as the room design plan changes), you should try to make notes on how you zoomed your pdf to have a matching image size (in number of pixels) next time. Rescaling and adjusting is currently not an option
of Shield_NM_CT.

## Scaling the floor map
To tell the software of the scale of the image you will need to draw a line on the floorplan and tell the actual length of that line in meters. Use the Scale tab. Mouse-click and drag to draw the line and press
Return or the 'Get positions' button to register the line end points as the scale line. Set the length.

## Adding NM sources

## Adding CT sources

## Adding other kV sources

## Saving and loading data as project
After adding data, these can be saved as a project as files in a project folder. The folder will contain the tables of areas, walls and sources as .csv files together with the floorplan image and general values (number of workdays to sum, floor heights and materials between floors) saved as a .yaml file.

Later these files can be loaded as a project by selecting the project folder.

If you have used the IDL version of this software and saved project as .dat file, this .dat file can be imported from the File menu.