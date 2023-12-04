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
While editing the default settings, changes will be saved to .yaml files in the Config folder. If multiple users save to the same files they will be warned (hopefully...).

### Isotopes

### CT doserate maps

### Materials

### Shield data

### Color settings
