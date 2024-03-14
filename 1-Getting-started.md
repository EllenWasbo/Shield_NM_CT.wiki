<!-- WIKIDOC PDFONLY
<h1 class="breakbefore">###_WIKIDOC_TITLE_###</h1>
WIKIDOC PDFONLY -->

* [Download and run as exe](#exe-file)
* [Download and run as python code](#install-the-python-package)
  * [Run the python code in dedicated virtual environment](#run-the-python-code-in-dedicated-virtual-environment)
  * [Run the python code without dedicated virtual environment](#run-the-python-code-without-dedicated-virtual-environment)
  * [Run python code with Spyder](#run-python-code-with-spyder)

## Exe file

It is recommended to run the Python version to better report errors, but if that is not an option or too unfamiliar to you, please feel free to use the exe version. The exe version will not be updated as frequently as the Python version so that would be another drawback to consider.<br>
Download the zip file for [v2.0.1](https://www.dropbox.com/scl/fi/k3o6x2xba4i9zyp7qwnyf/Shield_NM_CT_v2.0.1.zip?rlkey=t33imkn5d41a9m72yijm7hibf&dl=0), extract the files and find Shield_NM_CT.exe in the Shield_NM_CT folder.

## Install the python package
From [Code](https://github.com/EllenWasbo/Shield_NM_CT) press the Code button and find the link to download the zip in the dropdown menu (or clone the repository if you are familiar with that). 

## Run the python code in dedicated virtual environment
This is how I prefer running the code. If you are not allowed to create a virtual environment or have other issues with this option due to restrictions on your hospital computer - try the [other options below](#run-the-python-code-without-dedicated-virtual-environment).

If using PyCharm start a new project / virtual environment. If running the conde cmd.exe in Anaconda, create and activate a new virtual environment:

```bash
conda create --name vShield
conda activate vShield
```

Now when you have an active virtual environment:
```bash
cd <to the folder above folder src>
```

Note before the next step: If you are planning to use Spyder (editor/developing tool for Python) you should consider deleting the lines about PyQt5 and matplotlib from the file setup.cfg from the folder above src to avoid messing with Spyder. Edit setup.cfg in e.g. notepad. Or you could try and see if the code below give any warnings and then uninstall pyqt5 and matplotlib after that.

```bash
pip install -e .
```
(If warnings about pytq5: `pip uninstall pyqt5` and possibly `pip uninstall matplotlib`)
On my hospital computer I need to [edit the .condarc file](https://conda.io/projects/conda/en/latest/user-guide/configuration/use-condarc.html) to set the proxy_servers settings before running pip install -e .

To run the application:
```bash
python -m Shield_NM_CT.Shield_NM_CT
```
If you did remove PyQt5 from setup.cfg above and you get errors about the program not finding modules PyQt... Rerun the install with the PyQt5 and matplotlib back in place for setup.cfg (copy from the original file).

If running the code from cmd.exe in Anaconda you will need to activate the virtual environment if the cmd.exe window has been closed:
 ```bash
conda activate vShield
python -m Shield_NM_CT.Shield_NM_CT
```

## Run the python code without dedicated virtual environment
If you run other Python programs than imageQC, please make sure that the required python packages (requirements.txt) are not in conflict with your other
Python programs. You could try deleting those lines from requirements.txt. If you are running Spyder you should probably remove PyQt5 and matplotlib from requirements.txt to avoid issues.

Clone the repository from GitHub or download the zip. Then using Anaconda start the cmd.exe Prompt:

```bash
cd <to the folder above folder src>
pip install --user --proxy=http://<proxyserver_name>:<port#> -r requirements.txt
```
On my hospital computer I need the --proxy=http://<proxyserver_name>:<port#> as an argument to the pip install arguments. If your not behind a proxy server skip that argument.

Now to run the code you will need to run a script to redefine import statements (they need to be different than in the solution installing imageQC as a package).

Still in the folder above src:
```bash
cd <to the helper_scripts folder>
python -m replace_import.py
```
Locate src folder in the popup dialog. Yes to remove Shield_NM_CT. from the import statements.

Now go back to the folder above src and then to the src/Shield_NM_CT folder.
```bash
cd ..
cd src\Shield_NM_CT
python -m Shield_NM_CT
```

Next time cd to src\Shield_NM_CT and run Shield_NM_CT is the only thing you will need to start the program. 
On my hospital computer I needed to uninstall PyQt5 after installing all from requirements.txt as Spyder needed an older version. 
If that is also the case for you:

```bash
pip uninstall PyQt5
```
Verify that you remove it from your user folder and accept with Y for yes. Then you can try running Shield_NM_CT again.


## Run python code with Spyder

Do the same as above except for tha last bit on how to run Shield_NM_CT. Open ...src\Shield_NM_CT\Shield_NM_CT.py in Spyder and run the file.
