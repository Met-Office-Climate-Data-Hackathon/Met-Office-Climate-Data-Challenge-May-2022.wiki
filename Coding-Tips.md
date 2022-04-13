
# Setting up GitHub
* [Getting started with GitHub](https://docs.github.com/en/get-started)
* [GitHub Training Mannual](https://githubtraining.github.io/training-manual/#/01_getting_ready_for_class)
* [GitHub Guides (Walk through of GitHub functionality)](https://docs.github.com/en)

# Setting up your code environment 
Depending on which challenge you are tackling, you may need different specialised tools, but there is a core set of tools for dealing with Meteorological data that is likely to be needed by all groups. The easiest way to install these is through [conda](https://docs.conda.io/projects/conda/en/latest/user-guide/getting-started.html). The Met Office Data Science Community of Practice has a [conda requirements](https://github.com/MetOffice/data_science_cop) file that contains the most commonly needed files, so setting up this environment on your platform is the easiest way to get started.

To use the file to setup the environment, run the following command:

conda env setup --file requirements.yml

### Platforms
Depending on what you may be familiar with, there are different platforms on which you can set up this coding environment, including:

* Windows/Linux/Mac desktop/laptop/VM - Install conda and the enviroment in the standard way described above.
* JASMIN (accesible to those from academic/research instituitions - See Getting started guide.
* Cloud: AWS Sagemaker - Getting Started
* Cloud: Azure ML - Getting Started

# Dealing with climate data
## "Gotchas" - common issues with using climate model data
### Data formats
* **A year may have only 360 days** Climate models can use different calendars (or number of days per year). For example, the Met Office Hadley Centre models used in the UK Climate Projections are based on a 360-day year. Other models use a 365 day year without leap years. Whilst some software is unable to translate between these conventions, such as R's netcdf4 library, there are multiple Python Iris/xarray packages that are able to translate calendar units (e.g. hours since 01/01/1970) as well as R's PClCt package.

* **Longitudinal ranges** Some netCDF files cover 0 < longitude < 360° while others -180° < longitude < 180°.

### Definitions
* **Variables may be defined differently** Observational data is usually measuring something slightly different to the climate model output, e.g. surface temperature in observations are at 2m and the climate model output usually 1.5m.
* **Annual means start in December** Annual mean values for the UK Climate Projections are calculated December to December.
* **Meteorological season definitions** The seasons are winter (Dec-Jan-Feb), spring (March-April-May), summer (June-July-August), autumn (September, October, November)
* **Check the units** Check that you have interpreted the units correctly. For example, precipitation, evaporation, soil moisture can have units of mm/day, mm/month or kg/m2/s.

### Data analysis
* **Models contain biases**, i.e. when comparing climate model data with observations, there are often systematic differences. This can affect how you use climate model for applications. [Please refer to the UKCP Guidance on Bias correction ](https://www.metoffice.gov.uk/binaries/content/assets/metofficegovuk/pdf/research/ukcp/ukcp18-guidance---how-to-bias-correct.pdf)
* **Some variables are not normally distributed** such as precipitation and evaporation (although their anomalies/changes compared to a baseline are). This means that you can't use statisical analysis such as Student T-Test without some processing of the data, e.g. transforming the data.

## Jupyter notebook examples
For examples of how to load climate data and use some basic analysis methods, we refer you to [this repository](https://github.com/Met-Office-Climate-Data-Hackathon/Example-notebooks/tree/main/notebooks) of example notebooks created for a previous hackathon.
### Python examples
* [Example 1](https://github.com/COP26-Hackathon/Met-Office-Climate-Data-Challenge-March_2021/blob/main/notebooks/example_1_ukcp_with_iris.ipynb): Reading, analysing and plotting UK Climate Projections data using Python package Iris.
* [Example 2](https://github.com/COP26-Hackathon/Met-Office-Climate-Data-Challenge-March_2021/blob/main/notebooks/example_2_ukcp_with_xarray.ipynb): Reading, analysing and plotting UK Climate Projections data using Python package xarray.
* [Example 3](https://github.com/COP26-Hackathon/Met-Office-Climate-Data-Challenge-March_2021/blob/main/notebooks/example_3_downloading_uk_climate_projections_data.ipynb): Different ways to download UK Climate Projections datasets.
* [Example 4](https://github.com/COP26-Hackathon/Met-Office-Climate-Data-Challenge-March_2021/blob/main/notebooks/example_4_xclim_demonstration_with_xarray.ipynb): A demonstration of the Python package xclim which calculates indices related to mean, minimum and maximum daily temperature, daily precipitation etc..

### R Example
* [Example 5](https://github.com/COP26-Hackathon/Met-Office-Climate-Data-Challenge-March_2021/blob/main/notebooks/example_5_ukcp_with_R.md) Reading, analysing and plotting UK Climate Projections data using R