<!-- WIKIDOC PDFONLY
<h1 class="breakbefore">###_WIKIDOC_TITLE_###</h1>
WIKIDOC PDFONLY -->

The Settings manager can be used to view and edit [local settings](#local-settings-user-references) (specific to user) and [global settings](#global-settings-config-folder)) (available to multiple users through a shared config folder).

## Local settings (User Preferences)
The main purpose of the local settings is to give the system information about where to find the global settings = the config folder. The config folder can be shared between many users if located on a path available to all the users.
In addition, the user preferences can set some GUI preferences (font size and an option to use dark mode).
Current annotation settings (font size, linewidth) will also be saved when the program is closed.
The settings is saved in user_perferences.yaml (can be opened in any text editor) in C:\Users\username\AppData\Roaming\Shield_NM_CT (or similar path - might differ from system to system) or at startup you can choose to save it to C:\temp\Shield_NM_CT (if sharing computer with others and/or the username folder is deleted on log off).
If Shield_NM_CR cannot find user preferences in AppData or Temp you will be asked to generate a new user preferences file and link to the config folder.

## Global settings (Config folder)
While editing the default settings, changes will be saved to .yaml files in the Config folder.

### Isotopes
All isotopes to be used for calculations need to be defined in Settings - Isotopes.
Here halflife and gamma ray constants are given. The gamma ray constant should be given for a point source and the estimate for the case where the isotope is within a patient.

Default values in Shield_NM_CT:<br>
For F-18 the dose rate constants come from [AAPM TG108](https://www.aapm.org/pubs/reports/detail.asp?docid=107). For Tc-99m, I-123 and I-131 the dose rate constants come from [RPII 09/01](https://inis.iaea.org/collection/NCLCollectionStore/_Public/41/081/41081618.pdf?r=1).
For Lu-177 the gamma ray constants are found from [Bellamy et al (2022)](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC9667277/) who measured external doses 1m away from 230 Lu-177 patients. The doserate from the patients is in Shield_NM_CT set as default to the average doserate that they found (0.0037 uSv/h per MBq). The range was 0.0024-0.0058 uSv/h per MBq so if you would like a more conservative calculation you may increase this number.

Dose rate constants are also given in [Radionuclide Information Booklet (2025)](https://open.canada.ca/data/en/info/ac988c2a-ce33-4e8e-bf64-2c052c50892f). These values (if the column Effective is chosen) are generally lower (2-35%) than the default factors in Shield_NM_CT and do not include dose rates from patient. The user is free to change and save these values.

When adding new isotopes one may choose isotopes from the list of isotopes defined in the Booklet and also add the shielding properties given in the Booklet.

<img src="https://github.com/EllenWasbo/wiki_images/blob/main/Shield_NM_CT/settings_isotopes.png" width="1200" />

### CT scatter models
The CT scatter models are based on [Wallace et al (2012)](https://pubmed.ncbi.nlm.nih.gov/22327169/) and the suggested models Body and Head are included.

<img width="944" alt="image" src="https://github.com/EllenWasbo/Shield_NM_CT/assets/16964680/bf45648a-5afc-4eda-9363-18cc4fa27565">

In addition there is an option to soften the border between the rear/front and the side of the gantry for a specified 
range (in degrees).

Also, as the measured values tend to show a flatter ray-front than spherical, there is an option to flatten a specified
range at front or rear with a specified power. In these sectors the doserates are multiplied by <br>
`(1 - abs(sin(a - A)))^P`<br>
where
* a = the angle for the pixel in the given coordinatesystem,
* A = the specified angle where flattening should start/stop
* P = the flattening power

<img width="944" alt="image" src="https://github.com/EllenWasbo/Shield_NM_CT/assets/16964680/bfdd2d78-da11-4132-b5f4-1432797fbf9a">

The model is fit to data for isodose map for a Siemens Edge scanner. This model is available as Siemens140 (as the isodose map is given by uGy/mAs at 140 kVp).

The image below link the different parameters to the figure by arrows and color coded angle segments.

<img src="https://github.com/EllenWasbo/wiki_images/blob/main/Shield_NM_CT/ct_model_explained.png" width="1200" />

### Materials
Before defining shielding properties for different materials the material have to be defined by name.<br> 
Some visual settings can also be defined: 
* color of the walls with this material 
* whether the thickness should represent the true thickness

Showing the true thickness makes little sence when using very thin materials (typically a few mm of lead). The line thickness will never be less than the line thickness defined for general annotations.

<img width="944" alt="image" src="https://github.com/EllenWasbo/Shield_NM_CT/assets/16964680/24445cf9-f9e7-4f26-8558-f0469cea0a8d">

### Shield data
For each combination of shielding material and source type information on how to calculate the transmission should be given either by the Archer equation or by half and tenth value layers. The Archer equation will be used if the alpha, beta and gamma values are set. Else first and second half and tenth value layers will be used according to the method described in the Canadian [Radionuclide Information Booklet (2025)](https://open.canada.ca/data/en/info/ac988c2a-ce33-4e8e-bf64-2c052c50892f).
By default alpha, beta, gamma are defined for F-18 according to [AAPM TG108](https://www.aapm.org/pubs/reports/detail.asp?docid=107). The remaining isotopes have defined HVL/TVL from the Canadian Booklet (as of default unless you have a config file from versions prior to 2.1.1). When adding other isotopes or adding steel as material this booklet may be used. There is an option to import values from the 2025 Booklet when adding isotopes in Settings - isotopes or when editing Shield data for a specific material. CT spectrums of 120 and 140 kVp according to NCRP 149.

<img src="https://github.com/EllenWasbo/wiki_images/blob/main/Shield_NM_CT/settings_shield_data.png" width="1200" />

### Color settings
To visual illustration of areas within or outside tolerance values for total dose and doserate the colormaps can be set.
By default the settings are set according to Norwegian legislation where the dose should be within 1.0 mSv/year 
for radiation workers and within 0.25 mSv/year for the general public. 0.5 mSv/year is included to better show the grading in between these limits.
Default number of days to calculate is also 230, which correspond to number of working days per year as the dose limits are given per year. 

<img src="https://github.com/EllenWasbo/wiki_images/blob/main/Shield_NM_CT/settings_colormaps.png" width="1200" />

Norwegian legislation also demand doserates lower than 7.5 uSv/h outside the room where a source is positioned. Some vendors recommend maximum 1 uSv/h above natural background for equipments like PET and gamma camera. This is why the default colorchanges for maximum doserate calulations are set to these two values.
