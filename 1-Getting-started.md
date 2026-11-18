<!-- WIKIDOC PDFONLY
<h1 class="breakbefore">###_WIKIDOC_TITLE_###</h1>
WIKIDOC PDFONLY -->

* [Download and run as exe](#exe-file)
* [Download and run as python code](#run-python-code)
  * [Create and activate a virtual environment](#create-and-activate-a-virtual-environment)
  * [Install Shield_NM_CT and related packages in the virtual environment](#install-shield_nm_ct-and-related-packages-in-the-virtual-environment)
  * [Run Shield_NM_CT](#run-shield_nm_ct)

## Exe file

It is recommended to run the Python version to better report errors, but if that is not an option or too unfamiliar to you, please feel free to use the exe version. The exe version will not be updated as frequently as the Python version so that would be another drawback to consider.<br>
Download the [zip file](https://www.dropbox.com/scl/fi/m0jkt8mukl040ves3v57i/Shield_NM_CT.zip?rlkey=et89x4cji8pskv6p29vfyaw5i&st=4evz7kil&dl=0) (version 2.1.6), extract the files and find Shield_NM_CT.exe in the Shield_NM_CT folder.

## Run python code
From [Code](https://github.com/EllenWasbo/Shield_NM_CT) press the Code button and find the link to download the zip in the dropdown menu (or clone the repository if you are familiar with that). 

Shield_NM_CT require **python version 3.11-3.13**.

### Create and activate a virtual environment
If using a Python installation with **command window** (cmd.exe or similar):
* Navigate by cd to the folder where your have the downloaded code-files.
* Create a virtual environment in this folder: ```python -m venv vShield```
* Activate the virtual environment with
  * Windows: ```vShield\Scripts\activate.bat```
  * macOS/Linux: ```source vShield/bin/activate```
* Navigate by cd to the folder above folder src (in the folder with code-files)

If running Python via **Visual Studio Code** (with admin rights to create virtual environment):
* File - Open Folder ... and select the folder above the folder called "src"
* Ctrl + Shift + P and write "python crea" to find "Python: Create environment...". If missing you may hav to install Python extensions.
* Select Venv
* Select a compatible Python version (3.11-3.13) and OK. This will create a folder called .venv in your selected folder holding your virtual environment.
* `.venv\Scripts\activate` to activate the virtual environment

If using **PyCharm**: Start a project to activate a virtual environment.

If using **Anaconda** start the cmd.exe Prompt:
```bash
conda create --name vShield
conda activate vShield
cd <to the folder above folder src>
```

To verify your current python version (3.11-3.13) you can use this command in the command window (`python --version`).

NB - if you are upgrading to v2.1 from v2.0 you should make sure to delete the previous virtual environment to avoid conflict between PyQt5 and PyQt6 or uninstall PyQt5 (`pip uninstall PyQt5`) when/if you get the error.

### Install Shield_NM_CT and related packages in the virtual environment
Make sure that your virtual environment as active and the current path the folder above the src folder.
```bash
cd <to the folder above folder src>
pip install -e .
```

### Run Shield_NM_CT
Make sure that your virtual environment is active (by navigating to where you created your environment and using the same method of activating this environment as described above).
```bash
python -m Shield_NM_CT.Shield_NM_CT
```
