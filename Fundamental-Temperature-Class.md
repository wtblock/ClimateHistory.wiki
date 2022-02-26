# class CClimateTemperature
Contains a single month's temperature data that has been parsed from a line of text
stored in tmax, tmin, or tavg files which can be downloaded from this site:

https://www.ncei.noaa.gov/products/land-based-station/us-historical-climatology-network

The format for these files is a text file where the information is encoded
by column positions as defined in the following comments from the web site's
readme.txt file located here:

https://www.ncei.noaa.gov/pub/data/ushcn/v2.5/readme.txt

The data is divided into three categories:

> 1. Raw - data that has had no compensations
> 2. TOB - Time of Observation Bias
> 3. FLs.52j - Pairwise Homogenization Algorithm used

There are three different versions of the above categories

> 1. tavg - temperature average
> 2. tmax - temperature maximum
> 3. tmin - temperature minimum

The combination of these two categories yields 9 different file types that
can be downloaded from this page:

https://www.ncei.noaa.gov/pub/data/ushcn/v2.5/

Each line of text from each of these files is formatted by column positions
and the constructor of this class parses a line of that text into the 
properties of this class.

The constructor is given a source line of text, the starting position of
a temperature value in the source line, and the type of measurement:

> 1. maximum, 
> 2. minimum, or 
> 3. average values. 

A source line contains a station ID, the year of the reading and 12 monthly temperature data and looks like this:

	Station ID  Year Temp 1  Temp 2   ...  Temp 12
	USH00011084 1900 -9999    -9999   ...  2067a 3

The meaning of the temperature values is based on the measurement type and can be average, maximum, or minimum temperatures for the entire month.

## NOTES: 
Values of -9999 represent missing temperatures.

Each temperature is either a maximum, minimum, or average temperature depending on the extension of the file:

> 1. .tmax, 
> 2. .tmin, or 
> 3. .tavg

This class only stores a single temperature based on the starting position in the source line.

Flags - there are 3 characters following the temperatures that represent flags for: 

> 1. Data Measurement, 
> 2. Quality Control, and 
> 3. Data Source:

DMFLAG: data measurement flag, nine possible values:

> blank = no measurement information applicable

> a - i = number of days missing in calculation of monthly mean temperature

> E = The value is estimated using values from surrounding stations because a monthly value could not be computed from daily data; or, the pairwise homogenization algorithm removed the value because of too many apparent inhomogeneities occurring close together in time.

QCFLAG: quality control flag, seven possibilities within quality controlled unadjusted (qcu) dataset, and 2
possibilities within the quality controlled adjusted(qca) dataset.
Quality Controlled Unadjusted (QCU) QC Flags:

> BLANK = no failure of quality control check or could not be evaluated.

> D = monthly value is part of an annual series of values that are exactly the same (e. g. duplicated) within another year in the station's record.

> I = checks for internal consistency between TMAX and TMIN Flag is set when TMIN > TMAX for a given month.

> L = monthly value is isolated in time within the station record, and this is defined by having no immediate non-missing values 18 months on either side of the value.

> M = Manually flagged as erroneous.

> O = monthly value that is >= 5 bi - weight standard deviations from the bi - weight mean. Bi - weight statistics are calculated from a series of all non - missing values in the station's record for that particular month.

> S = monthly value has failed spatial consistency check. Any value found to be between 2.5 and 5.0 bi - weight standard deviations from the bi - weight mean, is more closely scrutinized by examining the 5 closest neighbors (not to exceed 500.0 km) and determine their associated distribution of respective z - scores. At least one of the neighbor stations must have a z score with the same sign as the target and its z - score must be greater than or equal to the z - score listed in column B(below), where column B is expressed as a function of the target z - score ranges (column A).

> ----------------------------

> A		| B

> ----------------------------

> 4.0 - 5.0	| 1.9

> ----------------------------

> 3.0 - 4.0	| 1.8

> ----------------------------

> 2.75 - 3.0	| 1.7

> ----------------------------

> 2.50 - 2.75     | 1.6

> W = monthly value is duplicated from the previous month, based upon regional and spatial criteria and is only applied from the year 2000 to the present.

Quality Controlled Adjusted (QCA) QC Flags:

> A = alternative method of adjustment used.

> M = values with a non-blank quality control flag in the "qcu" dataset are set to missing the adjusted dataset and given an "M" quality control flag.

## Class Image

This class is fundamental object for storing a single month of temperature data. The temperature is stored in a single property called Centigrade below:

> ![image](https://user-images.githubusercontent.com/44687173/155827389-d6bec190-8332-43e3-a427-5258b5b1c356.png)

These objects are stored in the CStationYear class as an array of 12 months and represents all of the measurements taken in a year by a single station.

***

