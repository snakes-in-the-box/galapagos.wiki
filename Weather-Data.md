###Weather Data
The following key is taken from the [fawn data site](ftp://agrofawn-prod01.osg.ufl.edu/fawnpub/data/README.txt):
####15_minute_obs/
  There are two files in this folder for each year of observations.
  * YYYY-1.csv.zip : contains stations 110 (Jay) through 310 (Brooksville)
  * YYYY-2.csv.zip : contains stations 320 (Apopka) through 490 (Arcadia)
  Look up the FAWN station ID here: http://fawn.ifas.ufl.edu/tour/location_info.php
  
####daily_summaries/
  Each file in this folder has daily summaries of data from each station,
  generally including avg, min, and max for readings and totals for cumulative
  measurements.

####FORMAT

Each zip file contains one data file in CSV (comma separated values) format 
and should open with most data oriented applications, like Excel.

####DATA COLUMN NOTES

**StationID** - The FAWN Station ID. You can look these up:
  http://fawn.ifas.ufl.edu/tour/location_info.php
  http://fawn.ifas.ufl.edu/controller.php/ftpData/stations/

**local_standard_time** (or "local_eastern_time") - This is the observation time
  in local standard time. For most stations this is GMT-5, others GMT-6. 
  You can see the GMT offset for all stations as the last column here:
  http://fawn.ifas.ufl.edu/controller.php/ftpData/stations/

**num_observations** - Number of observations collected during tot/sum period. Usually
  96, but on some days not all observations can be collected. On these days
  averages and totals will be less precise.  
  
**rfd_2m_wm2** - Solar Radiation, specifically Radiant Flux Density (W/m^2)

**trf_2m_MJm2** - Total Radiant Flux (total solar energy received in Megajoules/m^2)

**avg_rfd_2m_wm2** - Average solar radiation rate (Radiant Flux Density) for the day

**ETo_grass_mm** - Evapotranspiration calculated for a grassy surface (in mm).

**avg_wind_direction_10m_deg** - Unweighted average of all gathered directions. 
  I.e. this direction is not biased by the speed of wind.
  
**rh_2m_pct** - Relative Humidity (%)

**temp_dp_2m_C** - Dew Point Temperature (C)