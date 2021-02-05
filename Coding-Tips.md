Come back to this page for tips on how to set up your coding environment, read climate data files and links to examples.

## Setting up GitHub from (MB)

## Developer Environment (Conda) from (SH)

## Dealing with climate data (from FF/JP)

### "Gotchas" - common issues with climate model data
* Model contain biases, i.e. when comparing climate model data with observations, there are often systematic differences. This can affect how you use climate model for applications. Please refer to the [UKCP Guidance on Bias Correction](https://www.metoffice.gov.uk/binaries/content/assets/metofficegovuk/pdf/research/ukcp/ukcp18-guidance---how-to-bias-correct.pdf)
* Observational data is usually measuring something slightly different to the climate model output, e.g. surface temperature in observations are at 2m and the climate model output usually 1.5m.
* calendars affecting daily output
   * Met Office climate models: 360 day, CMIP5 have different calendars
   * Annual values for the climate models are calculated December to December
   * Seasons are winter (Dec-Jan-Feb), spring (March-April-May), summer (June-July-August), autumn (September, October, November)
   * Python Iris/xarray packages able to translate calendar units (e.g. hours since 01/01/1970) but other software unable to translate this e.g. R's netcdf4 library. (Link to text file for date translation)
* Variables such as precipitation and evaporation are not normally distributed (although their anomalies/changes compared to a baseline are). This means that you can't use statisical analysis such as Student T-Test without some processing of the data, e.g. transforming the data.
* Be careful of the units, particularly precipitation, evaporation, soil moisture - these variables can have units of mm/day, mm/month or kg/m2/s
* Be careful of the longitudinal coordinates. Some netcdf files cover 0 < longitude < 360 and others -180 < longitude < 180.

### Jupyter notebook examples (from FF/JP)
1. Downloading a dataset from STFC-CEDA using Python via OpenDAP, FTP
2. Reading UKCP Regional Climate Model data and combining across model ensemble
3. Reading UKCP Probabilistic Projections
4. Reading UKCP Marine
3. Sub-selecting datasets (by time, location, variable)
4. Cube statistics: calculating a mean, maximum, minimum and anomaly
5. Point to Iris help pages (see gallery)

### R examples (from MB)
