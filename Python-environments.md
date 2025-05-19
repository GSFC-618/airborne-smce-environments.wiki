PLACEHOLDER

Basic kernel management on the SMCE via the SHIFT SMCE [documentation](https://shift-smce-user-guide.readthedocs.io/en/latest/pages/jupyter_notebook_basics.html)

<br>

**NOTE: **The default location for new conda environments in the Airborne SMCE is: **${HOME}/user_envs**

<br>

**Example 1:** Setting up a basic geospatial environment

Working directory: `${HOME}/Github/airborne-smce-environments/python/pygeo`

`conda env create --file pygeo.yml`

This will create a new conda environment called `pygeo`

To make this new kernel available in your jupyter-hub environment, you can run:

`conda activate <your-env-name>`, for example `conda activate pygeo`

`pip install ipykernel`

`python -m ipykernel install --user --name=pygeo`

<br>

**Example 2:** Setting up the HYR-SENSE environment
