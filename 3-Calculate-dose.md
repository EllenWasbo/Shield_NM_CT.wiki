<!-- WIKIDOC PDFONLY
<h1 class="breakbefore">###_WIKIDOC_TITLE_###</h1>
WIKIDOC PDFONLY -->

## Calculating NM dose

## Calculating CT dose
A model based on [Wallace et al 2012](https://pubmed.ncbi.nlm.nih.gov/22327169/) is used to calculate the non-isotropic doserate of the CT. Wallace et al proposed some generic parameters specifying scatter factors per DLP at 1m in front, side and rear of gantry and giving the angles for which the gantry shield the dose. This model for body and head CT scans are defined as the scatter models 'Body' and 'Head'.

In addition, to also adjust for the overestimated front and rear scatter factors there is given an option to "flatten" the values in a specified sector.
Also, the sharp edge between front and rear to the side of the gantry can be smoothed over a specified angle range.

## Calculating dose from other kV sources