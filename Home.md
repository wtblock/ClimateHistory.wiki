# Welcome to the ClimateHistory wiki!

This is a simple Windows command line program to import climate history data from a folder on your computer and to generate a comma separated value (CSV) file which can be opened with Excel. When the program is executed without any parameters, usage information is displayed:

> ![image](https://user-images.githubusercontent.com/44687173/155847064-296e369d-8f87-4835-968a-8983323e5646.png)

## How to Download Data

The data can be accessed from the U. S. Historical Climate Network (USHCN):

> [U. S. Historical Climate Network (USHCN)](https://www.ncei.noaa.gov/pub/data/ushcn/v2.5/)

The page looks like this:

> ![image](https://user-images.githubusercontent.com/44687173/155847493-81669250-5255-49f3-9481-8b0de703492a.png)

Choose a working folder on your computer to download the files:

1. The file "ushcn-v2.5-stations.txt" lists all of the stations being used in the data files and their locations. Click on the link to that file to open it with your web browser and then save it to your working folder.
1. The data files are archived as .tar files inside of a .gz (gzip) file, which **requires two extractions**: extracting the .tar file from the .gz file and then extracting the data folders from the .tar file. I use a free utility called 7-Zip to do both extractions, but there are numerous utilities which can be used.
1. Three .gz files need to be loaded and I used these three: **"ushcn.tmax.latest.raw.tar.gz", "ushcn.tmin.latest.raw.tar.gz", and "ushcn.tavg.latest.raw.tar.gz".** The "raw" indicates the data has had no processing and they represent more than 100 years of maximum, minimum, and average data respectively. The "tob" and "FLs.52j" files can also be opened, but they should not all be in the same working folder because they all contain the same information.

After extracting the archives, the directory structure should look like this:

> ![image](https://user-images.githubusercontent.com/44687173/155848322-078cd7ce-952c-4029-aecd-ecd3dfb895c5.png)

## Running the Program

From the command prompt, change the directory to your working folder and run the program like this:

> ![image](https://user-images.githubusercontent.com/44687173/155848493-774e4a06-33e3-43c9-ad86-8c286abeea40.png)

If CommandHistory.EXE is not in your path, you will need to enter the full pathname to the program. The first parameter is "." in this case because we changed the directory to the location of the data. The second parameter is not required because the "ushcn-v2.5-stations.txt" text file is the default name.

When the program first starts running, the year and station names being processed will scroll by and will repeat three time for each of the folders. Since there are 1218 stations and roughly 130 years of data for each station for the three folders, that works out to be 1218 x 130 x 3 = 475,000 temperature records roughly which will need to be parsed. After all of the readings have scrolled by, the CSV data will be output on the screen unless you redirect that output to a file. 

Redirecting the output is the goal in order to create a comma separated value file that can be opened by Excel, so the command line should be modified like this:

> ClimateHistory . > "Climate History From 1895.CSV"

## Opening the Data in Excel

The name of the file you redirect to can be anything you choose, but I named mine to be from 1895 because the earlier year's data is pretty sparse and after I opened in Excel, I deleted earlier years. Here is what the resulting file looks like:

> ![image](https://user-images.githubusercontent.com/44687173/155849174-0746b8fa-014e-4af1-842f-e7d365cb62dd.png)

### Column Descriptions

The column names and their description are as follows:

1. Year - the year the data was acquired.
1. Max Stat - the number of maximum stations.
1. Min Stat - the number of minimum stations.
1. Avg Stat - the number of average stations.
1. Max Read - the number of valid maximum readings.
1. Min Read - the number of valid minimum readings.
1. Avg Read - the number of valid average readings.
1. Maximum - the average maximum temperature in degree F.
1. Minimum - the average minimum temperature in degrees F. 
1. Average - the average temperature in degrees F.
1. %>90 - the percentage of maximum readings greater than 90 degrees F.
1. %>95 - the percentage of maximum readings greater than 95 degrees F.
1. %>100 - the percentage of maximum readings greater than 100 degrees F.
1. %>105 - the percentage of maximum readings greater than 105 degrees F.
1. %>110 - the percentage of maximum readings greater than 110 degrees F.
1. %>120 - the percentage of maximum readings greater than 120 degrees F.
1. %>125 - the percentage of maximum readings greater than 125 degrees F.

### Some Possible Excel Charts

Percent of temperatures Above 90 degrees F:
> ![image](https://user-images.githubusercontent.com/44687173/155849628-dbe3eb4a-1a58-422c-8478-cc00165ef7c5.png)

Average temperature in degrees F:
> ![image](https://user-images.githubusercontent.com/44687173/155849692-4a15ac6c-0c08-471c-b03f-6f24ad401c2f.png)

Number of stations:
> ![image](https://user-images.githubusercontent.com/44687173/155849714-e232fcdf-c9e1-49dc-b637-a29d2a6514f0.png)

Number of readings:
> ![image](https://user-images.githubusercontent.com/44687173/155849732-d0038b81-7f3e-4d6a-a7bf-78c529a02f61.png)

## Conclusion

Being an engineer, looking at data is important to me and with all of the talk about climate change, I wanted to see what the data looks like firsthand.

If you read the "readme.txt" from the site, you will see there are flags next to each temperature measurement. Currently I am reading the flags, but I am not processing that information until I have a better understanding of them. When I refer to "valid" data above, I am ignoring temperatures with a value of -9999 that is defined as missing data.

***
