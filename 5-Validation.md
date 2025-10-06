<!-- WIKIDOC PDFONLY
<h1 class="breakbefore">###_WIKIDOC_TITLE_###</h1>
WIKIDOC PDFONLY -->

## Calculation examples NM
From the tests folder you may find the 'Simple project' with one isotope placed on a simple map with a lead and a concrete wall. Calculation points are added to test different simplified conditions.
This is used for validation when releasing new versions to assure that the calculations are still correct. You may also use this to validate your own added or edited configuration settings.

Calculations are based on the formalism described in [AAPM TG108](https://aapm.onlinelibrary.wiley.com/doi/epdf/10.1118/1.2135911).

The source is a point source of F-18 of 100 MBq arriving this location 1 hour later and staying for 1 hour. This happens once pr workday for 1000 workdays. The occupation factor for the blue area is set to 0.1.

<img alt="image" src="https://github.com/EllenWasbo/Shield_NM_CT/assets/16964680/23ce4331-1238-4e24-ba6c-b445a16ea7ab">
<img width="356" alt="image" src="https://github.com/EllenWasbo/Shield_NM_CT/assets/16964680/e153720c-92b2-42bf-bd3c-26fbf9212831">

Maximum doserate (uSv/h) 1m from this location without shielding (calculation point 'left'):<br>
`= gamma ray constant (uSv/h per MBq @ 1m) * activity at t0 (MBq) * decay in t1 * transmission / distance (m) ^2`<br>
`= 0.143 * 100 * exp(-ln(2)*1/1.83) * 1 / 1^2`<br>
`= 9.79 uSv/h`

If the source was marked with 'in patient', the gamma ray constant would be replaced by the gamma ray constant from patient (0.092 uSv/h per MBq @ 1m for F-18).

and dose in mSv over the 1000 workdays (calculation point 'left'):<br>
`= 0.001 (mSv/uSv) * occupancy factor * workdays * # pr workday * gamma ray constant (uSv/h per MBq @ 1m) * activity at t1 (MBq) * integral over the duration * transmission / distance (m) ^2`<br>
`= 0.001 * 1 * 1000 * 1 * 0.143 * [100 * exp(-ln(2)*t1/1.83))] * [~~duration~~ * 1.83/(ln(2)*~~duration~~) * [1 - exp(-ln(2)*duration/1.83] ] * 1 / 1^2`<br>
`= 8.15 mSv`

The calculation point 'right' have the same conditions except having a occupation factor of 0.1. The maximum doserate is the same, but the dose in mSv over the specified number of workdays are affected by the occupancy factor and thus the dose is one tenth of the dose in calculation point 'left'.

Calculation points at 2 m left and right are reduced to 1/4 by the inverse square law compared to the same at 1m.

Behind the lead and concrete wall the transmission factor is less than 1, calculated using the [Archer model](https://pubmed.ncbi.nlm.nih.gov/6853171/) (also described in AAPM TG 108) if alpha, beta and gamma is given for the isotope/material combination (Settings - Shield data).

For F18 the Archer model is used for lead and concrete. For the purpose of validating we find transmission factors from AAPM TG 108 table IV:<br>
Transmission through 2mm lead = 0.7873<br>
Transmission through 20 cm concrete = 0.0904<br>

Point 'top' should be the same as calculation point 'left' * 0.7873 = 8.15 mSv * 0.7873 = 6.416 mSv<br>
Point 'bottom' should be the same as calculation point 'left' * 0.0904 = 8.15 mSv * 0.0904 = 0.737 mSv<br>
These calculations fits with the calculations shown above.

Calculation of distances stops at 0.1 m (to avoid dividing by zero). The calculation point at center is thus 1/(0.1^2) = 100 times the values found at 1m.

Now we change the isotope to Tc-99m of 100 MBq at t0, arriving this point 3 hours after (t1).

<img width="45%" alt="image" src="https://github.com/EllenWasbo/Shield_NM_CT/assets/16964680/8d338dd1-0dc9-4510-a467-081fc3d9a51f">
<img width="45%" alt="image" src="https://github.com/EllenWasbo/wiki_images/blob/main/Shield_NM_CT/valid_Tc_99m_table.png">

Maximum doserate (uSv/h) 1m from this location without shielding (calculation point 'left'):<br>
`= gamma ray constant (uSv/h per MBq @ 1m) in patient * activity at t0 (MBq) * decay in t1 * transmission / distance (m) ^2`<br>
`= 0.0195 * 100 * exp(-ln(2)*t1/6.01) * 1 / 1^2`<br>
`= 1.38 uSv/h`

and dose in mSv over the 1000 workdays (calculation point 'left'):<br>
`= 0.001 (mSv/uSv) * occupancy factor * workdays * # pr workday * gamma ray constant (uSv/h per MBq @ 1m) * activity at t1 (MBq) * integral over the duration * transmission / distance (m) ^2`<br>
`= 0.001 * 1 * 1000 * 1 * 0.0195 * [100 * exp(-ln(2)*t1/6.01))] * [~~duration~~ * 6.01/(ln(2)*~~duration~~) * [1 - exp(-ln(2)*duration/6.01] ] * 1 / 1^2`<br>
`= 1.30 mSv`

Behind the lead and concrete wall the transmission factor is less than 1, calculated using the model proposed in [Radionuclide Information Booklet (2025)](https://open.canada.ca/data/en/info/ac988c2a-ce33-4e8e-bf64-2c052c50892f) using the first and second half and tenth value layers (HVL1, HVL2, TVL1, TVL2). In short; HVL1 is used for shielding with thickness less than HVL1, HVL2 is used after HVL1 if thickness is less than TVL1, TVL2 is used after TVL1 if thickness is larger than TVL1.

From the booklet:<br>
Lead: 1st HVL = 0.36, 2nd HVL = 0.31, 1st TVL = 1.06, 2nd TVL = 0.94<br>
Transmission through t = 2mm lead `= 0.1 * 10 ^-[t-TVL1]/TVL2) = 0.01`<br>
Concrete: 1st HVL = 66.6, 2nd HVL = 31.7, 1st TVL = 135.3, 2nd TVL = 83.7<br>
Transmission through 200 mm concrete `= 0.0169`<br>

Point 'top' behind 2mm lead should be the same as calculation `point 'left' * 0.0126 = 1.30 mSv * 0.01 = 0.013 mSv`<br>
Point 'bottom' behind concrete should be the same as calculation `point 'left' * 0.0169 = 1.30 mSv * 0.0169 = 0.022 mSv`<br>
These calculations fits with the calculations shown above.

## Validating Siemens CT isodose map
The CT scatter model "Siemens140" included has been fitted to the isodose map for CT Edge from Siemens. 
From the tests folder you may find the project folder 'SiemensCT_verify'. The images below shows the resulting dosemap from 100 days of 100 mAs pr patient and 10 patients pr day. A total mAs of 100 pr patient is very low, but ok for this example with simple numbers. The next images visualize the resulting differences between this model in Shield_NM_CT and the tabulated isodose map from Siemens. The sagital map is found by repeated calculations at different floor heights. The focus while fitting has been the outer values of the Siemens dose map. Values close to the border of the segment shielded by the gantry are not very precise with little practical consequence to shielding strategies. The shielding effect of the patient support table can not be simulated by this model and the values under the table will be overestimated.

<img src="https://github.com/EllenWasbo/wiki_images/blob/main/Shield_NM_CT/valid_ct_model_dosemap.png" width="45%" />
<img src="https://github.com/EllenWasbo/wiki_images/blob/main/Shield_NM_CT/valid_ct_model_points.png" width="45%" />

<img src="https://github.com/EllenWasbo/wiki_images/blob/main/Shield_NM_CT/valid_ct_model_siemens_cor.png" width="40%" />
<img src="https://github.com/EllenWasbo/wiki_images/blob/main/Shield_NM_CT/valid_ct_model_siemens_sag.png" width="50%" />
