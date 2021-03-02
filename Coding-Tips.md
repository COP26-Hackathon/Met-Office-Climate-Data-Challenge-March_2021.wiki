Come back to this page for tips on how to set up your coding environment, read climate data files and links to example.

# Contents
* [Setting up GitHub](#setting-up-github)
* [Setting up your code environment](#setting-up-your-code-environment)
* [Dealing with climate data](#dealing-with-climate-data)
   * [Gotchas" - common issues with climate model data](#gotchas---common-issues-with-climate-model-data)
   * [Jupyter notebook examples](#jupyter-notebook-examples)

# Setting up GitHub
* [Getting started with GitHub](https://docs.github.com/en/free-pro-team@latest/github/getting-started-with-github)
* [GitHub Training Manual](https://githubtraining.github.io/training-manual/#/01_getting_ready_for_class)
* [GitHub Guides (Walk-throughs of GitHub functionality)](https://guides.github.com/) 

# Setting up your code environment
Depending on which challenge you are tackling, you may different specialised tools, but there is a core set of tools for dealing with Meteorological data that is likely to be needed by all groups. The easiest way to install these is through [conda](https://docs.conda.io/projects/conda/en/latest/user-guide/getting-started.html). The [Met Office Data Science Community of Practice](https://github.com/MetOffice/data_science_cop) has a [conda requirements file ](https://github.com/MetOffice/data_science_cop/blob/master/requirements.yml )that contains the most commonly needed files, so setting upo this environment on your platform is the easiest way to get started. 

To use the file to setup the environment, run the following command:

`conda env setup --file requirements.yml`

### Platforms
Depending on what you may be familiar with, there are different platforms on which you can set up this coding environment, including:
* windows/linux/mac desktop/laptop/VM - Install conda and the enviroment in the standard way described above.
* JASMIN (accesible to those from academic/research instituitions - See [Getting started](https://help.jasmin.ac.uk/article/189-get-started-with-jasmin) guide.
* Cloud: AWS Sagemaker - [Getting Started](https://docs.aws.amazon.com/sagemaker/latest/dg/gs.html)
* Cloud: Azure ML - [Getting Started](https://techcommunity.microsoft.com/t5/itops-talk-blog/step-by-step-getting-started-with-azure-machine-learning/ba-p/331327)

# Dealing with climate data

## "Gotchas" - common issues with using climate model data
### Data formats
* **A year may have only 360 days** Climate models can use different calendars (or number of days per year). For example, the Met Office Hadley Centre models used in the UK Climate Projections are based on a 360-day year. Other models use a 365 day year without leap years. Python Iris/xarray packages are able to translate calendar units (e.g. hours since 01/01/1970) but other software unable to translate this e.g. R's netcdf4 library. (Link to text file for date translation)
* **Longitudinal ranges** Some netCDF files cover 0 < longitude < 360° while others -180° < longitude < 180°.

### Definitions
* **Variables may be defined differently** Observational data is usually measuring something slightly different to the climate model output, e.g. surface temperature in observations are at 2m and the climate model output usually 1.5m.
* **Annual means start in December** Annual mean values for the UK Climate Projections are calculated December to December.
* **Meteorological season definitions** The seasons are winter (Dec-Jan-Feb), spring (March-April-May), summer (June-July-August), autumn (September, October, November)
* **Check the units** Check that you have interpreted the units correctly. For example, precipitation, evaporation, soil moisture can have units of mm/day, mm/month or kg/m<sup>2</sup>/s.

### Data analysis
* **Models contain biases**, i.e. when comparing climate model data with observations, there are often systematic differences. This can affect how you use climate model for applications. Please refer to the [UKCP Guidance on Bias Correction](https://www.metoffice.gov.uk/binaries/content/assets/metofficegovuk/pdf/research/ukcp/ukcp18-guidance---how-to-bias-correct.pdf)
* **Some variables are not normally distributed** such as precipitation and evaporation (although their anomalies/changes compared to a baseline are). This means that you can't use statisical analysis such as Student T-Test without some processing of the data, e.g. transforming the data.

## Jupyter notebook examples
### Python examples
* [Example 1](https://github.com/COP26-Hackathon/Met-Office-Climate-Data-Challenge-March_2021/blob/main/notebooks/example_1_ukcp_with_iris.ipynb): Reading, analysing and plotting UK Climate Projections data using Python package [Iris](https://scitools-iris.readthedocs.io/en/stable).
* [Example 2](https://github.com/COP26-Hackathon/Met-Office-Climate-Data-Challenge-March_2021/blob/main/notebooks/example_2_ukcp_with_xarray.ipynb): Reading, analysing and plotting UK Climate Projections data using Python package [xarray](http://xarray.pydata.org/en/stable).
* [Example 3](https://github.com/COP26-Hackathon/Met-Office-Climate-Data-Challenge-March_2021/blob/main/notebooks/example_3_downloading_uk_climate_projections_data.ipynb): Different ways to download UK Climate Projections datasets.
* [Example 4](https://github.com/COP26-Hackathon/Met-Office-Climate-Data-Challenge-March_2021/blob/main/notebooks/example_4_xclim_demonstration_with_xarray.ipynb): A demonstration of the Python package [xclim](https://xclim.readthedocs.io/en/stable) which calculates indices related to mean, minimum and maximum daily temperature, daily precipitation etc..

### R Example
* [Example 5](https://github.com/COP26-Hackathon/Met-Office-Climate-Data-Challenge-March_2021/blob/main/notebooks/example_5_ukcp_with_R.md) Reading, analysing and plotting UK Climate Projections data using R.