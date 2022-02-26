# CStationYear Class
This class contains a single year of data for a single station and is
capable of parsing a single line of data from a tmax, tmin, or tavg file 
which can be downloaded from the following web site:

https://www.ncei.noaa.gov/products/land-based-station/us-historical-climatology-network

The format for these files is a text file where the information is encoded
by column positions as defined in the following fragment from the web site's
readme.txt file located here:

https://www.ncei.noaa.gov/pub/data/ushcn/v2.5/readme.txt

The following is a fragment of the readme.txt file pertinent to this class:

## 2.2 DATA

Monthly data in the USHCN v2.5 data use a "3 flag" format
similar to that used within the Global Historical Climatology
Network - Daily (GHCN - Daily) and GHCN - Monthly (version 3) datasets.

### 2.2.1 DATA FORMAT

	Variable  Columns  Type
	--------  ------ - ----

	ID         1 - 11  Char
	YEAR      13 - 16  Int
	VALUE1    17 - 22  Int
	DMFLAG1   23 - 23  Char
	QCFLAG1   24 - 24  Char
	DSFLAG1   25 - 25  Char
	.         .        .
	.         .        .
	.         .        .
	VALUE12  116 - 121 Int
	DMFLAG12 122 - 122 Char
	QCFLAG12 123 - 123 Char
	DSFLAG12 124 - 124 Char

## Variable Definitions

ID: 11 character alphanumeric identifier:
	characters 1 - 2 = Country Code ('US' for all USHCN stations)
	character 3 = Network code ('H' for Historical Climatology Network)
	digits 4 - 11 = '00' + 6 - digit Cooperative Observer Identification Number

YEAR : 4 digit year of the station record.

VALUE : monthly value (MISSING = -9999). Temperature values are in
	hundredths of a degree Celsius, but are expressed as whole
	integers (e. g. divide by 100.0 to get whole degrees Celsius).

## Data Location
This data can be found here:

https://www.ncei.noaa.gov/pub/data/ushcn/v2.5/

## Class Image

The CStationYear class is a collection of 12 CClimateTemperature objects representing one year of data for a single station:

> ![image](https://user-images.githubusercontent.com/44687173/155827898-24af7c17-ad77-4d8a-b059-08a9c6f76c34.png)

The temperatures are stored in the m_arrMonts member variable and accessed by the Month property.

***
