<!-- WIKIDOC PDFONLY
<h1 class="breakbefore">###_WIKIDOC_TITLE_###</h1>
WIKIDOC PDFONLY -->

## Calculating NM dose
Dose and doserate from radioaktive sources are calculated based on methods described in [AAPM TG108](https://www.aapm.org/pubs/reports/detail.asp?docid=107) for PET isotopes.

First, dose pr workday and maximum uSv/h is calculated without shielding for each source:<br>
maximum doserate @ 1m = activity decayed until t1 * the gamma ray constant (point or in patient) * rest void fraction <br>
dose pr workday @ 1m = maximum doserate * integral over duration * number of procedures pr workday<br>

Next - for each source, calculating the shielding for each wall (if same floor):
* finding the sector affected by the wall
* calculating transmission factor for the affected sector
* the user may choose that material thickness should be corrected geomatrically to account for reduced transmission when oblique paths throught the wall (NB - might underestimate for scattered radiation taking another shorter path through the  wall).

If calculating dose for the floor above or below the walls are ignored, using the material and thickness for the floor separation.

All doses will be corrected by the inverse square law by finding the distance to the source for each pixel. Distances shorter than 0.1m will be set to 0.1m to avoid dividing by zero and doses closer to the source is not relevant for shielding purposes.<br>
If at the same floor, the dose is corrected by the occupancy factors. For the floor above or below an occupancy factor of 1 will always be used. The occupancy factors will not affect the maximum doserates.<br>

And finally the dose per workday will be multiplied by the given number of workdays specified.

Take a look at the numeric examples in [chapter 5 Validation](5-Validation).

## Calculating CT dose
A model based on [Wallace et al 2012](https://pubmed.ncbi.nlm.nih.gov/22327169/) is used to calculate the non-isotropic doserate of the CT. Wallace et al proposed some generic parameters specifying scatter factors per DLP at 1m in front, side and rear of gantry and giving the angles for which the gantry shield the dose. The proposed generic models for body and head CT scans are defined as the scatter models 'Body' and 'Head'.

To smooth the border between front/rear scatter factors and the factors shielded by the gantry you may also specify a sector for which the front/rear scatter factors are linearly lowered towards the side of the gantry.

As can be seen in the paper by Wallace et al, the spherical model at front and rear may overestimate the scatter factors. To account for this there is given an option to "flatten" the values in a specified sector. This is used to estimate a fit for the scatter factors given.

Read more about how to [create new or edit the CT scatter models](4-Settings#ct-scatter-models).

## Calculating dose from other kV sources
The calculations of kV sources with isotropic dose distribution will be similar to calculating CT dose except for a simple spherical model of the scattered radiation.