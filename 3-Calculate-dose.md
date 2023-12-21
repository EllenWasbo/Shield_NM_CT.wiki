<!-- WIKIDOC PDFONLY
<h1 class="breakbefore">###_WIKIDOC_TITLE_###</h1>
WIKIDOC PDFONLY -->

## Calculating NM dose

## Calculating CT dose
A model based on [Wallace et al 2012](https://pubmed.ncbi.nlm.nih.gov/22327169/) is used to calculate the non-isotropic doserate of the CT. Wallace et al proposed some generic parameters specifying scatter factors per DLP at 1m in front, side and rear of gantry and giving the angles for which the gantry shield the dose. The proposed generic models for body and head CT scans are defined as the scatter models 'Body' and 'Head'.

To smooth the border between front/rear scatter factors and the factors shielded by the gantry you may also specify a sector for which the front/rear scatter factors are linearly lowered towards the side of the gantry.

As can be seen in the paper by Wallace et al, the spherical model at front and rear may overestimate the scatter factors. To account for this there is given an option to "flatten" the values in a specified sector. This is used to estimate a fit for the scatter factors given

## Calculating dose from other kV sources