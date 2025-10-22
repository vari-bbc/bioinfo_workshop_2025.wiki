# Using `Jupyter` on  the HPC

This part of workshop goes into using OnDemand (`Jupyter Notebook` and `VS Code` plugins) to run an interactive notebook running `Python` on the HPC. 

### What's Jupyter

>Jupyter is a large umbrella project that covers different software offerings and tools, including the popular [Jupyter Notebook](https://jupyter-notebook.readthedocs.io/en/latest/) and [JupyterLab](https://jupyterlab.readthedocs.io/en/latest/) web-based notebook authoring and editing applications.

- **Jupyter = server + kernel(s) + a web UI.** 
	- The server manages files/sessions.
	- `kernels` run code (Python, R, Julia, etc.).
	- **Notebook** or **JupyterLab** provides the User Interface. 

## Creating a Jupyter Notebook server

1. Login into [OnDemand](https://ondemand.vai.zone)
2. Click  in the Jupyter Notebook App icon.

<img width="1459" height="804" alt="ondemand_login1" src="https://github.com/user-attachments/assets/60af164f-38d4-4803-ac50-417b5839cd2d" />


3. Choose the following options
	- **Python Version**
		`bbc2/python3/python-3.13.7_for_jupyter`
		
	- **Partition**
		`workshop`
		
	- **\#CPUs**
		`2`
		
	- **Runtime (in hours)**
		`2`
		
3. Click **Launch**. You will be redirected to the interactive sessions tab.

<img width="1378" height="1082" alt="ondemand_sess1" src="https://github.com/user-attachments/assets/68f6873c-97e1-43b8-93aa-c4e3b8bb242f" />


Take a closer look on how the Jupyter Notebook is run on the HPC :


> [!NOTE]
> The first time you run, a python virtual env is created in your /home folder, and jupyter is installed into it using pip. This may take a few minutes, but subsequent jobs will be faster.

5. On the interactive sessions tab, click **Connect to Jupyter**.


## Jupyter Dashboard

<img width="1378" height="778" alt="jp_server1" src="https://github.com/user-attachments/assets/90a097e9-6dd4-4cab-a416-1dbac4695f59" />


The dashboard displays a file explorer of the working directory, which in our case is `/home`. You can see the folder of the virtual environment we are using: `jupyter_bbc2_python3_python-3.13.7_for_jupyter_`. For each python version you load, there is going to be a dedicated installation of a base virtual environment.


There is also the **Running** tab, which let's you see which kernels and terminals are running. It's useful if you have multiple notebooks running with different kernels, and lets you shut down processes to free resources if needed.

You can use the File menu or the **New** button to create:
- Jupyter Notebook (.ipynb)
- Terminal session
- Console 
- New File (text)
- New Folder

We are going to create a new terminal window to create a new virtual environment and `kernel`.
## Environments

There are multiple ways to run a Jupyter Notebook with isolate dependencies per project, which avoids polluting your base python installation, and make reproducibility easier. Using `venv`, `virtualenv`, or `conda` depends on your needs and preference. 

- **venv**:  
    A simple, lightweight option included with Python.
    `python -m venv .venv && source .venv/bin/activate`
- **virtualenv**:  
    An enhanced alternative to `venv`, offering better performance and compatibility with older Python versions.
    `python -m pip install --user virtualenv && python -m virtualenv .venv`
- **conda**:  
    `conda create -n myenv python=3.13.7 conda activate myenv`
    To make the environment available as a Jupyter kernel, install `ipykernel` within it.


In our case, we are going to use `venv`.

1. Open a Terminal session in the Dashboard.

>[!TIP]
>Always check which version of `python` and `pip` are active in your path. Specially if your `conda` auto-activates when a new session starts. You can check this with the command `which`.

2. Create a virtual environment 

```bash
python -m venv .venv_workshop
```

This will create a hidden folder called `.venv_workshop` in your home directory.

2. Activate the environment

```bash
source .venv_workshop/bin/activate
```

3. Install packages

```bash
pip install ipykernel biopython numpy pandas
```

Only `ipykernel` it's required to run the notebook.


4. Create a Jupyter kernel with a custom name "workshop".

```bash
python -m ipykernel install --user --name=workshop --display-name "Python (workshop)"
```

>[!NOTE]
>A **kernel** is the process that executes your code; each notebook is attached to exactly one kernel at a time. You can run as many `kernels` as you need

This command means:
- `--user`: Installs the kernel spec in the user's Jupyter directory.
- `--name`: Specifies the internal name of the kernel.
- `--display-name`: Specifies the name that will appear in Jupyter's kernel selection menu.

You can use  `jupyter kernelspec list` to check all available kernels.

<details>
<summary>Click here for conda instructions</summary>
<pre> # create & activate <br> conda create -n hpc-demo python=3.11 -y <br> conda activate hpc-demo <br> <br> # install packages <br> conda install -y ipykernel biopython numpy pandas <br> <br> # register this environment as a Jupyter kernel <br> python -m ipykernel install --user --name hpc-demo --display-name "Python (hpc-demo)"</pre>
</details>


## Using the Notebook

Create a new **Jupyter Notebook** either by using the menu (`File` > `New` > `Notebook`), or check if there is an `Untitled.ipynb` that was created in your working directory.

<img width="1378" height="898" alt="nb_1" src="https://github.com/user-attachments/assets/3374095c-7323-4cf5-aaf5-a34e299b7423" />


Once you open a new notebook, you will be ask to choose a **kernel**. If everything went smoothly, you should be able to choose the `"Python (workshop)"` kernel from the list. 

Now you will be able to run `python` code inside the interactive notebook cells and use any packages you have installed in your environment. It's also possible to install new packages with `pip` on the terminal, just be mindful of what environment is activated.

- Let's do a sanity check and see which Python/kernel it's using. Create a empty **code cell** and run the following:

```python
import sys, os
print("Python version:", sys.version)
print("Executable:    ", sys.executable)
print("VIRTUAL_ENV:   ", os.environ.get("VIRTUAL_ENV"))
```

Then create a Markdown cell with the following text:

```markdown
# A first-level heading
## A second-level heading
### A third-level heading
This is normal text.
```

- What about the packages we installed?

```python
import pandas as pd
import numpy as np
from Bio.Seq import Seq
```

- Let's check how a data frame looks in Jupyter.

```python
df = pd.DataFrame({
    "sample_id": [f"S{i:03d}" for i in range(1, 6)],
    "value": [1.2, 3.4, 2.2, 5.5, 4.1],
    "group": ["A", "A", "B", "B", "A"],
})

# In notebooks, the last expression renders as an HTML table:
df
```

- The `Biopython` `Bio.Seq` module provides the `Seq` object, which provides a number of string like methods:

```python
from Bio.Seq import Seq
seq = Seq("ATGGCCATTGTAATGGGCCGCTGAAAGGGTGCCCGATAG")
print("DNA seq:            ", seq)
print("Reverse complement: ", seq.reverse_complement())
print("Protein (translate):", seq.translate())
```



## JupyterLab

Do you see a button in the top right of the Notebook that says `JupyterLab`? Let's click it.

>**JupyterLab** is an enhanced, next-generation interface for Project Jupyter, offering a more flexible and powerful environment than the classic Jupyter Notebook.

### Advantages of Using **JupyterLab** Over the Classic **Notebook**

- **Multi-Document Interface** – Work with multiple notebooks and files side by side.
- **IDE-Like Features** – Offers drag-and-drop, command palette, and split views.
- **Better File Management** – Edit and view various file types in one place.
- **Extension Support** – Easily add tools like Git or variable inspectors.
- **Modern Interface** – More intuitive and efficient for complex workflows.
- **Enhanced Outputs** – View and compare multiple results simultaneously.


# Using VS Code

It is also possible to run **Jupyter Notebooks** using **VS Code** on the HPC. This functionality is given by the **Jupyter Extension**, which is available with OnDemand. Some advantages to **Jupyter Notebook**:

- Full code editor that can open/run notebooks and plain `.py` scripts in an “interactive” notebook view.
- Strong **debugging** for notebooks and scripts (breakpoints in cells, variable views).
- `VS Code` makes switching interpreters across the whole workspace convenient.


To try **VS Code**, and check the interactive features these notebooks can provide, we are going to copy some files from this `GitHub` repo.

1. Create a `VS Code` interactive session on OnDemand.

>[!TIP]
You can follow the instructions [from the first workshop](https://github.com/vari-bbc/bioinfo_workshop_2025/wiki/Workshop-1A-%E2%80%90-Advanced-Tool-Tips-and-Tricks). Use the same settings as shown.

- **Working Directory:** leave empty.
- **Partition:** `workshop,short`
- **Runtime:** 2 (hours)

2. Open a new terminal.
3. Load the python module we have used thus far:

``` bash
module load bbc2/python3/python-3.13.7_for_jupyter
```

4. Create a new `venv` virtual environment following the steps used in [Environments](#Environments). Let's change the name of the folder and append `_adv` at the end:

```bash
python -m venv .venv_workshop_adv
```

Then activate the environment.

<details>
<summary>Click here for the rest of the instructions</summary>
<pre> # activate de environment <br> source .venv_workshop_adv/bin/activate<br> </pre>
</details>

5. Clone the repo using `git`. This will copy all the files into your home directory.

```
git clone https://github.com/vari-bbc/bioinfo_workshop_2025.git
```

Look for the `requirments_workshop.txt` file. This file has a list of all packages we want to install with `pip`. 

6. Check what version of `pip` is activate. Install the dependencies with `pip`. 

```bash
pip install -r bioinfo_workshop_2025/requirements_workshop2.txt
```

7. Install the new kernel:

```bash
python -m ipykernel install --user --name=workshop_adv --display-name "Python (workshop_adv)"
```

8. Now open the `nb_workshop2.ipynb` notebook and select the `workshop_adv` kernel.




## References

- Project Jupyter: https://jupyter.org/
- JupyterLab docs: https://jupyterlab.readthedocs.io/en/stable/
- Classic Notebook docs: https://jupyter-notebook.readthedocs.io/en/stable/
- ipykernel (kernels in Jupyter): https://ipython.readthedocs.io/en/stable/install/kernel_install.html
- Jupyter directories (`jupyter --paths`): https://jupyter.readthedocs.io/en/latest/use/jupyter-directories.html
- Python `venv`: [https://docs.python.org/3/library/venv.html](https://docs.python.org/3/library/venv.html?utm_source=chatgpt.com)
- Conda envs: https://docs.conda.io/projects/conda/en/latest/user-guide/tasks/manage-environments.html
- Biopython: https://biopython.org/
- Open OnDemand docs: https://osc.github.io/ood-documentation/latest/