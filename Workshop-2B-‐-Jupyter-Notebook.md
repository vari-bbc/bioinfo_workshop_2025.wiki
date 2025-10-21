# Using `Jupyter` on  the HPC

This part of workshop goes into using OnDemand (`Jupyter Notebook` and `VS Code` plugins) to run an interactive notebook running `Python` on the HPC. 

## What's `Jupyter`

>Jupyter is a large umbrella project that covers many different software offerings and tools, including the popular [Jupyter Notebook](https://jupyter-notebook.readthedocs.io/en/latest/) and [JupyterLab](https://jupyterlab.readthedocs.io/en/latest/) web-based notebook authoring and editing applications.

- **Jupyter = server + kernel(s) + a web UI.** 
	- The server manages files/sessions.
	- `kernels` run code (Python, R, Julia, etc.).
	- **Notebook** or **JupyterLab** provides the UI. 

## Creating a Jupyter Notebook server

1. Login into [OnDemand](https://ondemand.vai.zone)
2. Click  in the Jupyter Notebook App icon.

img1

3. Choose the following options
	- **Python Version**
		`bbc2/python3/python-3.13.7_for_jupyter`
	- **Partition**
		`workshop`
	- **\#CPUs**
		`1`
		**Runtime (in hours)**
		`2`
4. Click **Launch**. You will be redirected to the interactive sessions tab.

img2

Take a closer look on how the Jupyter Notebook is run on the HPC :


> [!NOTE]
> The first time you run, a python virtual env is created in your /home folder, and jupyter is installed into it using pip. This may take a few minutes, but subsequent jobs will be faster.

5. On the interactive sessions tab, click **Connect to Jupyter**.


## Jupyter Dashboard

img3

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

There are multiple ways to run a Jupyter Notebook with isolate dependencies per project, which avoids polluting you base python installation, and make reproducibility easier. Using `venv`, `virtualenv`, or `conda` depends on your needs and preference. 

- **venv** (built into Python ≥ 3.3):  
    A simple, lightweight option included with Python.
    `python -m venv .venv && source .venv/bin/activate`
- **virtualenv** (faster, with extra features):  
    An enhanced alternative to `venv`, offering better performance and compatibility with older Python versions.
    `python -m pip install --user virtualenv && python -m virtualenv .venv`
- **conda/mamba** (recommended for scientific and GPU workloads):  
    Commonly used for data science environments that rely on compiled or GPU-accelerated libraries.
    `conda create -n myenv python=3.11 conda activate myenv`
    To make the environment available as a Jupyter kernel, install `ipykernel` within it.


In our case, we are going to use `venv`


1. Create a virtual environment 
`python -m venv .venv_worshop`

2. Activate the environment
`source .venv_worshop`/bin/activate`

3. Install required packages
`pip install pandas numpy ipykernel`

4. Create a Jupyter kernel with a custom name (e.g., "workshop")
`python -m ipykernel install --user --name=workshop --display-name "Python (workshop)"`

>[!TIP]
>Always check which version of `python` and `pip` are active in your path. Specially if your `conda` auto-activates when a new session starts.
