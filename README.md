# Data Cleaning

In this repository you will work through an example how to clean data. Since data cleaning is one part of an EDA, the containing notebook will help you with your first project.


## Set up your Environment

Please make sure you have forked the repo and set up a new virtual environment. For this purpose you can use the following commands:

The added [requirements file](requirements.txt) contains all libraries and dependencies we need to execute the data cleaning notebook.


### **`macOS`** type the following commands : 


- Install the virtual environment and the required packages by following commands:

    ```BASH
    pyenv local 3.11.3
    python -m venv .venv
    source .venv/bin/activate
    pip install --upgrade pip
    pip install -r requirements.txt
    ```
### **`WindowsOS`** type the following commands :

- Install the virtual environment and the required packages by following commands.

   For `PowerShell` CLI :

    ```PowerShell
    python -m venv .venv
    .venv\Scripts\Activate.ps1
    pip install --upgrade pip
    pip install -r requirements.txt
    ```

    For `BASH` CLI :
    ```
    python -m venv .venv
    source .venv/Scripts/activate
    pip install --upgrade pip
    pip install -r requirements.txt
    ```

    **`Note:`**
    If you encounter an error when trying to run `pip install --upgrade pip`, it could be because you are missing the -m flag to specify the Python interpreter. To resolve this, consider using the following command:

    ```Bash
    python.exe -m pip install --upgrade pip
    ```
    Adding the -m flag helps ensure that the pip command is executed within the context of the correct Python interpreter, which can resolve certain issues related to package installations and upgrades.


## Data

The dataset for the notebook is stored in the `data.zip` folder. To unzip the data folder directly in the terminal run

```sh
unzip data.zip
```

