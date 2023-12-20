<!-- WIKIDOC PDFONLY
<h1 class="breakbefore">###_WIKIDOC_TITLE_###</h1>
WIKIDOC PDFONLY -->

## Calculation examples NM
From the test folder you may find the 'Simple project' with one isotope placed on a simple map with a lead and a concrete wall. Calculation points are added to test different simplified conditions.
This is used for validation when releasing new versions to assure that the calculations are still correct. You may also use this to validate your own added or edited configuration settings.

Calculations are based on the formalism described in [AAPM TG108](https://aapm.onlinelibrary.wiley.com/doi/epdf/10.1118/1.2135911).

The source is a point source of F-18 of 100 MBq arriving this location 1 hour later and staying for 1 hour. This happens once pr workday for 1000 workdays. The occupation factor for the blue area is set to 0.1.

<img alt="image" src="https://github.com/EllenWasbo/Shield_NM_CT/assets/16964680/23ce4331-1238-4e24-ba6c-b445a16ea7ab">
<img width="356" alt="image" src="https://github.com/EllenWasbo/Shield_NM_CT/assets/16964680/e153720c-92b2-42bf-bd3c-26fbf9212831">

Maximum doserate (uSv/h) 1m from this location without shielding (calculation point 'left'):<br>
`= gamma ray constand (uSv/h per MBq @ 1m) * activity at t0 (MBq) * decay in t1 * transmission / distance (m) ^2`<br>
`= 0.143 * 100 * exp(-ln(2)*1/1.83) * 1 / 1^2`<br>
`= 9.79 uSv/h`

and dose in mSv over the 1000 workdays (calculation point 'left'):<br>
`= 0.001 (mSv/uSv) * occupancy factor * workdays * # pr workday * gamma ray constand (uSv/h per MBq @ 1m) * activity at t1 (MBq) * integral over the duration * transmission / distance (m) ^2`<br>
= 0.001 * 1 * 1000 * 1 * 0.143 * [100 * exp(-ln(2)*t1/1.83))] * [~~duration~~ * 1.83/(ln(2)*~~duration~~) * [1 - exp(-ln(2)*duration/1.83] ] * 1 / 1^2<br>
`= 8.15 mSv`

The calculation point 'right' have the same conditions except having a occupation factor of 0.1. The maximum doserate is the same, but the dose in mSv over the specified number of workdays are affected by the occupancy factor and thus the dose is one tenth of the dose in calculation point 'left'.


