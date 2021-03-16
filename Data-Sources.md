# Contents
- [Data security and licencing](#data-security-and-licencing)
- [Climate data (UK Climate Projections)](#climate-data--uk-climate-projections-)
  * [UK observations](#uk-observations)
  * [UK climate projections](#uk-climate-projections)
  * [Access to UKCP datasets (including HadUK-GRID)](#access-to-ukcp-datasets--including-haduk-grid-)
- [Ocean CO2 concentration and acidification](#ocean-co2-concentration-and-acidification)
- [Biodiversity data resources from DASSH](#biodiversity-data-resources-from-DASSH)
- [Sharing your data](#sharing-your-data)
- [Other data sources](#other-data-sources)
  * [Global datasets](#global-datasets)
  * [European datasets](#european-datasets)
  * [UK and Republic of Ireland datasets](#uk-and-republic-of-ireland-datasets)
  * [Other large databases](#other-large-databases)

# Data security and licencing
* Participants may use their own datasets or source publicly available datasets. 
* You can find below are list of datasets relevant to the Hackathon challenges. Many of these are open datasets.
* Each attendee is responsible for ensuring that their use of a dataset is in accordance with the applicable licence and the [Principles of Engagement & IPR](https://github.com/COP26-Hackathon/Met-Office-Climate-Data-Challenge-March_2021/wiki/Principles-of-engagement-&-IPR).
* Outputs from the event will be published and available to the public. 

For general information on data licencing see [Creative Commons](https://creativecommons.org/licenses) and [Open Government Licence](http://www.nationalarchives.gov.uk/doc/open-government-licence/version/3)

# Climate data (UK Climate Projections)
**Using climate data can be daunting at first and so we recommend familiarising yourself with the data formats before embarking on application development. The [UKCP website](https://ukclimateprojections.metoffice.gov.uk/) provides an overview of what is available and the [Guidance on Data Availability, Access and Formats](https://www.metoffice.gov.uk/binaries/content/assets/metofficegovuk/pdf/research/ukcp/ukcp18-guidance-data-availability-access-and-formats.pdf) should provide you with the information required to handle the datasets.**

## UK observations
You can access Met Office observed raw data via the [CEDA Data Archive](https://catalogue.ceda.ac.uk/uuid/4dc8450d889a491ebb20e724debe2dfb). Details of these datasets, called HadUK-Grid can be found on the [Met Office web pages](https://www.metoffice.gov.uk/research/climate/maps-and-data/data/haduk-grid/haduk-grid)

## UK climate projections
If you're not familiar with netCDF files (see here for details) and/or would prefer to use text or comma-separated-value files, you should head to the [UKCP User Interface](https://ukclimateprojections-ui.metoffice.gov.uk/ui/home). You can also find summary information  in [this spreadsheet](https://www.metoffice.gov.uk/pub/data/weather/uk/ukcp18/science-reports/UKCP18-Key-results.xlsx) for the UKCP Probabilistic Projections at the UKCP web pages.

If you're familiar with netCDF files and/or wish to learn how to use them, then check out the [Jupyter Notebooks](https://github.com/COP26-Hackathon/Met-Office-Climate-Data-Challenge-March_2021/wiki/Coding-Tips) which set out examples of how to access and read the data available at the [CEDA Data Archive](https://catalogue.ceda.ac.uk/uuid/c700e47ca45d4c43b213fe879863d589).

If you're a application developer and wish to see the UKCP User Interface in action, you can find the Python code available at this [repository](https://github.com/ukcp-data/ukcp-data-processor).

## Access to UKCP datasets (including HadUK-GRID)
You can find information on how to access the UKCP datasets in [Guidance on Data Availability, Access and Formats](https://www.metoffice.gov.uk/binaries/content/assets/metofficegovuk/pdf/research/ukcp/ukcp18-guidance-data-availability-access-and-formats.pdf). In summary, there a four ways to gain access to the data and require registration:
1. Through [UKCP User Interface](https://ukclimateprojections-ui.metoffice.gov.uk) (for datasets over the UK only). You will need to register with the UKCP User Interface (click "Sign Up"). Note that you can also directly access the User Interface Web Processing Service too through the [UKCP UI API client](https://github.com/ukcp-data/ukcp-api-client) described on the UKCP UI help pages [here](https://ukclimateprojections-ui.metoffice.gov.uk/help/api).
2. Through the CEDA Archive via
   1. **JASMIN**. If you're a university or UK Research Council researcher, you can access the datasets directly in JASMIN. You will need an account or [register for one](https://help.jasmin.ac.uk/article/4435-get-a-jasmin-account).
   2. **CEDA Catalogue**. You can peruse and download datasets through the [CEDA Catalogue](https://catalogue.ceda.ac.uk) via direct download from the web page.
   3. **FTP**. You can find datasets at ftp://ftp.ceda.ac.uk/ (see [CEDA help pages](https://help.ceda.ac.uk/article/280-ftp) for details).
   4. **OpenDAP API**. Details are on the [STFC-CEDA web pages](https://help.ceda.ac.uk/article/4442-ceda-opendap-scripted-interactions).

In summary, the following information is available:

| Dataset Name |Description | Link to CEDA Archive Record |
| :--- | :--- | :--- |
| HadUK-Grid |Observations for the UK up to 2019 | [HadUK-Grid at 5km](https://catalogue.ceda.ac.uk/uuid/2fd7c824e7e549809c1bc6a128ad74db) |
| UKCP Probabilistic Projections | Climate projections for the UK | [Probabilistic Projections at 25km](https://catalogue.ceda.ac.uk/uuid/9842e395f2d04f48a177c3550756bf98?search_url=%2F%253Fq%253Dukcp18%26sort_by%253Drelevance%26results_per_page%253D20) |
| UKCP Global, Regional, Local and Derived | Climate model output from Met Office Hadley Centre climate models as well as data from other international climate modelling centres | [UKCP Global (60km)](https://catalogue.ceda.ac.uk/uuid/f1a2fc3c120f400396a92f5de84d596a?search_url=%2F%253Fq%253Dukcp18%26sort_by%253Drelevance%26results_per_page%253D20), [UKCP Regional (12km)](https://catalogue.ceda.ac.uk/uuid/45b332cd72c14fb3beddb4bf05077c97), [UKCP Local (2.2km)](https://catalogue.ceda.ac.uk/uuid/ad2ac0ddd3f34210b0d6e19bfc335539), [Derived Projections](https://catalogue.ceda.ac.uk/uuid/1fcdc2b6eeaa4b7baa44a4126283ad6e) |
| UKCP Marine Projections | Sea level rise and storm surge projections around the UK coast for the 21st Century | [Time-mean sea level projections](https://catalogue.ceda.ac.uk/uuid/72407f08415c4b868c85b934033691b3?search_url=%2F%253Fq%253Dukcp18%26sort_by%253Drelevance%26results_per_page%253D20) |

# Ocean CO2 concentration and acidification
You can find information on the datasets provided by the Plymouth Marine Laboratory to help with this challenge at this [location](https://github.com/COP26-Hackathon/Met-Office-Climate-Data-Challenge-March_2021/tree/main/Wiki/assets/PML). The datasets are stored on Dropbox (links provided in the README.md documents) and are provided in CSV and netCDF formats. They include:
* [AMT](https://github.com/COP26-Hackathon/Met-Office-Climate-Data-Challenge-March_2021/tree/main/Wiki/assets/PML/AMT) Surface sea-water (sw) pH and fCO2 from multiple transects of the Atlantic Meridional Transect.
* [GLODAP](https://github.com/COP26-Hackathon/Met-Office-Climate-Data-Challenge-March_2021/tree/main/Wiki/assets/PML/GLODAP) Global, multidecadal research ship transects of pH and pCO2
* [UK Shelf](https://github.com/COP26-Hackathon/Met-Office-Climate-Data-Challenge-March_2021/tree/main/Wiki/assets/PML/UK%20Shelf) Surface sea-water (sw) pH and fCO2 from multiple research cruise expeditions in the Celtic Sea in 2015
* [WCO](https://github.com/COP26-Hackathon/Met-Office-Climate-Data-Challenge-March_2021/tree/main/Wiki/assets/PML/WCO) Surface pH and pCO2 from the Western Channel Observatory
Further details provided at the above links.

# Biodiversity data resources from DASSH
You can find information covering [sources of biodiversity data](https://github.com/COP26-Hackathon/Met-Office-Climate-Data-Challenge-March_2021/blob/main/Wiki/assets/DASSH-Where%20can%20I%20find%20publicly%20available%20biodiversity%20data.pdf), a [brief guide on usage](https://github.com/COP26-Hackathon/Met-Office-Climate-Data-Challenge-March_2021/blob/main/Wiki/assets/DASSH-How%20do%20I%20use%20publicly%20available%20biodiversity%20data.pdf) and another elaborating on the [available datasets available through DASSH](https://github.com/COP26-Hackathon/Met-Office-Climate-Data-Challenge-March_2021/blob/main/Wiki/assets/DASSH-More%20information%20about%20DASSH%20data.pdf) (the archive for marine species and habitats data) specifically. These documents are designed to be at an introductory level.

# Sharing your data
If you would like to share your data in the hackathon, provide us with the details (location, description, access information) and we'll add them to this page.

# Other data sources
The following tables include datasets that may be useful for the Hackathon challenges. This list is not exhaustive and will be updated in the runup to the event. 

## Global datasets
| Type of Data | Source | Description |
| :--- | :--- | :--- |
| Biodiversity | [OBIS](https://obis.org) | Source of marine biodiversity data. Users can also view global biodiversity trends and statistics about the data they are viewing |
| Climate | [Climate Research Unit](https://sites.uea.ac.uk/cru/data) | |
| Climate | [CLIMDEX](https://www.climdex.org/learn/datasets/) | Climate extremes indices |
| Climate | [ESGF CMIP6](https://esgf-index1.ceda.ac.uk/projects/cmip6-ceda) | Climate projections data feeding into the latest IPCC 6th Assessment report |
| Climate | [Met Office](https://www.metoffice.gov.uk/hadobs/) | Met Office Hadley Centre observations datasets |
| Climate | [HAPPI](https://www.happimip.org/happi_data) | Half a degree Additional warming, Prognosis and Projected Impacts |
| Climate | [PANGAEA](https://www.pangaea.de) | |
| Environment | [UNEP](http://geodata.grid.unep.ch) | Environmental data explorer |
| Environment | [British Antarctic Survey](https://www.bas.ac.uk/data/) | |
| Geospatial| [ArcGIS](https://hub.arcgis.com/search) | Database of geospatial data |
| Geospatial | [CIESIN](https://sedac.ciesin.columbia.edu/data/sets/browse) | |
| Geospatial | [Natural Earth Data](http://www.naturalearthdata.com) | |
| Geospatial| [OpenStreetMap](http://wiki.openstreetmap.org/wiki/Downloading_data) | |
| Geospatial| [SRTM](https://dwtkns.com/srtm30m/) | Global Digital Elevation Data from NASA's Shuttle Radar Topography Mission|
| Geospatial| [REMA](https://www.pgc.umn.edu/data/rema/) | Digital Surface Model of Antarctica at 8-meter spatial resolution|
| Government | [United Nations](http://data.un.org/) | |
| Government | [World Bank](http://data.worldbank.org/developers/climate-data-api) | | 
| Marine | [ICES](https://ecosystemdata.ices.dk/) | Oceanographic and ecosystem datasets |
| Marine | [World Ocean Database](https://www.ncei.noaa.gov/products/world-ocean-database) | Subsurface ocean profile data by National Centers for Environmental Information |
| Marine | [Cliwoc](https://webs.ucm.es/info/cliwoc/index.htm) | Climatological database for the world's oceans |
| Marine | [GEBCO](https://www.gebco.net/) | Global bathymetric data available as NetCDF , GeoTIFF or ESRI ASCII raster|
| Marine | [Allen Coral Atlas](https://allencoralatlas.org/) | Global map of coral extents, with benthic zone classification |


## European datasets (Multiple Data Types)
| Type of Data | Source | Description |
| :--- | :--- | :--- |
| Climate | [Copernicus Climate Data Store](https://cds.climate.copernicus.eu/#!/home) | |
| Government | [European Environment Agency](https://www.eea.europa.eu/data-and-maps) | |
| Government | [EUROSTAT](https://ec.europa.eu/eurostat/data/database) | |
| Marine| [SeaDataNet](https://www.seadatanet.org/Data-Access) | Data from more than 110 national oceanographic data centres and marine data centres from 35 countries riparian to all European seas | |
| Marine | [EMODnet](https://www.emodnet.eu/en) | Data portals for Bathymetry, geology, seabed habitats, biology, chemical and physical parameters and human activity. It also has a mapper tool to allow users to search, view and download map layers |

## UK and Republic of Ireland datasets
| Type of Data | Source | Description |
| :--- | :--- | :--- |
| Biodiversity | [GBIF](https://www.gbif.org) | This has both marine and terrestrial data. Users can search for biodiversity data using a range of filters so you can be as generic or specific as you like, and view it on a map viewer. This might be useful for teams focusing on the rewilding projects. |
| Biodiversity | [NBN Atlas](https://nbnatlas.org) | Marine and terrestrial biodiversity data |
| Geospatial | [Ordnance Survey](https://osdatahub.os.uk) | Mapping data for the GB via [Downloads and APIs](https://osdatahub.os.uk). [Examples](https://labs.os.uk/public/os-data-hub-examples/) and [Tutorials](https://labs.os.uk/public/os-data-hub-tutorials/)  |
| Government | [GOV.UK](https://data.gov.uk) | Database of governmental Database|
| Government | [Office for National Statistics](https://www.ons.gov.uk) | Wide ranging information for the UK by the Office for National Statistics | |
| Government | [OpenDataNI](https://www.opendatani.gov.uk/) | |
| Government | [Scottish Environment Protection Agency](https://www.sepa.org.uk/environment/environmental-data) | |
| Environment | [British Geological Survey](https://www.bgs.ac.uk/geological-data/datasets) | Geological data including [offshore geological maps](https://www.bgs.ac.uk/technologies/web-map-services-wms/web-map-services-wms-offshore-marine/) | |
| Environment | [British Oceanographic Data Centre](http://www.bodc.ac.uk) | Wide ranging oceanographic data | |
| Environment | [CEH UK Environmental Information Platform](https://eip.ceh.ac.uk/) | |
| Environment | [Defra Data Services Platform](https://environment.data.gov.uk) | Database of environmental data by Defra and [API](https://environment.data.gov.uk/apiportal)|
| Marine | [MEDIN](https://portal.medin.org.uk/portal/start.php) | Marine data across UK organisations | |
| Marine | [Cefas, WaveNet](http://wavenet.cefas.co.uk/Map ) | |
| Marine | [Cefas Data Hub](http://data.cefas.co.uk/) | Centre for Environment Fisheries and Aquaculture Science data hub |
| Marine | [Channel Coastal Observatory](https://www.channelcoast.org) | [real-time data](https://www.channelcoast.org/realtimedata), [data catalogue](https://www.channelcoast.org/cco), [resources](https://www.channelcoast.org/ccoresources) |
| Marine | [Plymouth Coastal Observatory](https://southwest.coastalmonitoring.org/coastsnap-home) | SW regional beach monitoring |
| Marine | [UK National Tide Gauge Network](https://www.ntslf.org/data/uk-network-real-time) | Real time data |
| Marine | [Welsh coastal monitoring centre](http://www.welshcoastalmonitoringcentre.cymru/eng) | |
| Marine | [Marine Data Centre, Ireland](https://www.marine.ie/Home/site-area/data-services/data-services) | Datasets from the Marine Institute |
| Marine | [National Oceanography Centre](https:///www.noc.ac.uk) | Astronomical tide data using the Polpred API. Documentation available [here](https://apps.noc-innovations.co.uk/docs/polpred-api/index.html). This key can be used during the hackathon: TR3cBkmDqNdTo7qc. |
| Population | [National Population Database](https://data.gov.uk/dataset/72d8bf63-7cc2-48b6-8d97-a85d482bf29c/national-population-database) | Population datasets |

## Other large databases
| Type of Data | Source | Description |
| :--- | :--- | :--- |
| General | [Amazon Web Service](https://registry.opendata.aws/) | Database of open data available on the Amazon Web Service | 
| | https://planetos.com/ | |
| General | [OpenDataMonitor](https://opendatamonitor.eu/frontend/web/index.php) | |
