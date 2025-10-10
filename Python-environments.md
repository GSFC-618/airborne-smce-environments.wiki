PLACEHOLDER

Basic kernel management on the SMCE via the SHIFT SMCE [documentation](https://shift-smce-user-guide.readthedocs.io/en/latest/pages/jupyter_notebook_basics.html)

<br>

**NOTE: **The default location for new conda environments in the Airborne SMCE is: **${HOME}/user_envs**

*** NOTE!!  need to replace with instructions using mamba not conda install.  works faster and better, that was an error


<br>

**Example 1:** Setting up a basic geospatial environment

Working directory: `${HOME}/Github/airborne-smce-environments/python/pygeo`

`conda env create --file pygeo.yml`

or better using mamba, e.g.

`mamba env create --file pygeo.yml`

This will create a new conda environment called `pygeo`

To make this new kernel available in your jupyter-hub environment, you can run:

`conda activate <your-env-name>`, for example `conda activate pygeo`

`pip install ipykernel`

`python -m ipykernel install --user --name=pygeo`

You will now see the new kernel as an option in the launcher, for example:

![Screenshot 2025-05-19 at 3 12 46 PM](https://github.com/user-attachments/assets/f867641a-cd59-4731-8723-8c1999687870)

You can also remove that environment by running, e.g. 

`mamba remove -n pygeo --all`

and then clean up your Jupyter kernels

**List existing kernels**
jupyter kernelspec list

**Remove a Kernel**
jupyter kernelspec uninstall pygeo

<br>
<br>

**Example 2:** Setting up the HYR-SENSE environment

From your ${HOME}, you can start by running the conda create command, e.g. 

`conda env create --file Github/airborne-smce-environments/python/hyrsense/hyrsense.yml`

or 

`mamba env create --file Github/airborne-smce-environments/python/hyrsense/hyrsense.yml`

This will create a new conda environment called `hyr-sense`

To make this new kernel available in your jupyter-hub environment, you can run:

`conda activate <your-env-name>`, for example `conda activate hyr-sense`

`pip install ipykernel`

`python -m ipykernel install --user --name=hyr-sense`

You will now see the new kernel as an option in the launcher, for example:

<br>
<br>

**Example 3:** Setting up the HYR-SENSE environment with pixi

Create a new location to store the pixi environment, e.g. 

Copy the pixi.toml file to this new directory, e.g. 

run `pixi shell` to build the environment

run `pip install ipykernel`

run `python -m ipykernel install --user --name pixi_hyrsense --display-name "Python (Pixi: hyr-sense)"`