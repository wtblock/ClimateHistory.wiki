# Welcome to the ClimateHistory wiki!

This Windows command line application imports climate history data from a folder on your computer and generates a comma-separated values (CSV) file, which is compatible with Excel. Executing the program without any parameters will display usage information:

> ![image](https://user-images.githubusercontent.com/44687173/155847064-296e369d-8f87-4835-968a-8983323e5646.png)

> Command line with no parameters will display the usage information

## How to Download Data

The data can be accessed from the U. S. Historical Climate Network (USHCN):

> [U. S. Historical Climate Network (USHCN)](https://www.ncei.noaa.gov/pub/data/ushcn/v2.5/)

The page looks like this:

> ![image](https://user-images.githubusercontent.com/44687173/155847493-81669250-5255-49f3-9481-8b0de703492a.png)

> Index of the U. S. Historical Climate Data (USHCN) Online

Choose a working folder on your computer to download the files:

1. The file "ushcn-v2.5-stations.txt" lists all of the stations being used in the data files and their locations. Click on the link to that file to open it with your web browser and then save it to your working folder.
1. The data files are archived as .tar files inside of a .gz (gzip) file, which **requires two extractions**: extracting the .tar file from the .gz file and then extracting the data folders from the .tar file. I use a free utility called 7-Zip to do both extractions, but there are numerous utilities which can be used.
1. Three .gz files need to be loaded and I used these three: **"ushcn.tmax.latest.raw.tar.gz", "ushcn.tmin.latest.raw.tar.gz", and "ushcn.tavg.latest.raw.tar.gz".** The "raw" indicates the data has had no processing and they represent more than 100 years of maximum, minimum, and average data respectively. The "tob" and "FLs.52j" files can also be opened, but they should not all be in the same working folder because they all contain the same information.

> **NOTE**: In Windows 11, to prevent dual extraction, right-click the archive file and choose "Extract All..." from the context menu. Windows 11 will detect an embedded archive within another archive and will extract both simultaneously.

After extracting the archives, the directory structure may vary based on the method of extraction. However, the precise structure of the folders is not crucial, as the application will recursively search through all subfolders:

> ![image](https://user-images.githubusercontent.com/44687173/155848322-078cd7ce-952c-4029-aecd-ecd3dfb895c5.png)

> An example of what the download folder may look like locally depending on where the user chooses to place the data

## Running the Program

From the command prompt, change the directory to your working folder and run the program like this:

> ![image](https://user-images.githubusercontent.com/44687173/155848493-774e4a06-33e3-43c9-ad86-8c286abeea40.png)

> A simple command that presumes the application is within your execution path and the command window is directed at the working directory.

If CommandHistory.EXE is not in your path, you will need to enter the full pathname to the program. The first parameter is "." in this case because we changed the directory to the location of the data. The second parameter is not required because the "ushcn-v2.5-stations.txt" text file is the default name.

When the program first starts running, the year and station names being processed will scroll by and will repeat three time for each of the folders. Since there are 1218 stations and roughly 130 years of data for each station for the three folders, that works out to be 1218 x 130 x 3 = 475,000 temperature records roughly which will need to be parsed. After all of the readings have scrolled by, the CSV data will be output on the screen unless you redirect that output to a file. 

Redirecting the output is the goal in order to create a comma separated value file that can be opened by Excel, so the command line should be modified like this:

> ClimateHistory . > "Climate History From 1895.CSV"

## Opening the Data in Excel

The name of the file you redirect to can be anything you choose, but I named mine to be from 1895 because the earlier year's data is pretty sparse and after I opened in Excel, I deleted earlier years. Here is what the resulting file looks like:

> ![image](http://wtblock.org/downloads/Screenshot%202024-06-08%20210519.png)

> **NOTE**: The complexity of the workbook above is heightened due to the extraction of both "raw" data and "FLs.52j" data (see "mod" tab above). The intention is to house both data sets within a single workbook to facilitate comparative analysis.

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

> ![image](http://wtblock.org/downloads/USHCN%20Raw%20Data%20Percent%20of%20Days%20Greater%20Than%2090%20DegF.png)

> This plot represents the raw temperature data, indicating the percentage of days since 1895 with temperatures surpassing 90 degrees Fahrenheit. Key peaks are labeled to facilitate comparison with NOAA's adjusted data in the subsequent image.

> ![image](http://wtblock.org/downloads/USHCN%20Modified%20Data%20Percent%20of%20Days%20Greater%20Than%2090%20DegF.png)

> This graph depicts the NOAA-adjusted temperature data, showing the percentage of days since 1895 with temperatures exceeding 90 degrees Fahrenheit. Notable peaks are marked for easy comparison with the unmodified data in the preceding image.

> ![image](http://wtblock.org/downloads/USHCN%20Raw%20Data%20Maximum%20Temperature%20DegF.png)

> The plot depicts raw temperature data, showing the annual maximum temperatures in degrees Fahrenheit since 1895. Key peaks are marked for easy comparison with NOAA's adjusted temperature data presented in the following image.

> ![image](http://wtblock.org/downloads/USHCN%20Modified%20Data%20Maximum%20Temperature%20DegF.png)

> The chart illustrates the adjusted temperature data from NOAA, highlighting the annual maximum temperatures in degrees Fahrenheit from 1895 onwards. Notable peaks are indicated to facilitate comparison with the unadjusted temperature data shown in the preceding image.

> ![image](http://wtblock.org/downloads/USHCN%20Raw%20Data%20Average%20Temperature%20DegF.png)

> The chart illustrates unadjusted temperature data, displaying the annual average temperatures in degrees Fahrenheit from 1895 onwards. Notable peaks are highlighted to facilitate comparison with the NOAA's adjusted temperature data, which is shown in the subsequent image.

> ![image](http://wtblock.org/downloads/USHCN%20Modified%20Data%20Average%20Temperature%20DegF.png)

> The chart presents NOAA's adjusted temperature data, emphasizing the annual average temperatures in degrees Fahrenheit starting from 1895. It marks significant peaks to aid in comparing with the unadjusted temperature data depicted in the previous image.

> ![image](http://wtblock.org/downloads/USHCN%20Raw%20Data%20Minimum%20Temperature%20DegF.png)

> The chart presents unadjusted temperature data, displaying the annual minimum temperatures in degrees Fahrenheit starting from 1895. It highlights significant peaks to aid in comparing with NOAA's adjusted temperature data, depicted in the following image.

> ![image](http://wtblock.org/downloads/USHCN%20Modified%20Data%20Minimum%20Temperature%20DegF.png)

> The chart displays NOAA's adjusted temperature data, highlighting the annual minimum temperatures in degrees Fahrenheit since 1895. It identifies notable peaks to facilitate comparison with the unadjusted temperature data shown in the preceding image.

### The Last Two Images are Interesting

The images depict the transformation of "raw" data into "FLs.52j" data, which is labeled as "Modified" in these visuals. What is the logical rationale for adjusting the data, specifically lowering all readings prior to the year 2000 and raising all readings post-2000?

> ![image](http://wtblock.org/downloads/USHCN%20Delta%20Maximum%20Temperatures%20Between%20Modified%20and%20Raw%20Data.png)

> The image illustrates the adjustments made by NOAA to the raw maximum temperature records for consistency with their computational models. It shows a plot where the raw data is subtracted from the adjusted data, demonstrating that older temperatures have been adjusted to appear colder and more recent temperatures adjusted to appear warmer.

> ![image](http://wtblock.org/downloads/USHCN%20Delta%20Percent%20of%20Days%20Over%2090%20Degrees%20Fahrenheit%20Between%20Modified%20and%20Raw%20Data.png)

> The image depicts the modifications NOAA has applied to the raw temperature records, specifically the percentage of days exceeding 90 degrees Fahrenheit, to align with their computational models. It presents a plot where the adjusted data is compared to the raw data, indicating that historical values have been altered to seem cooler, while more contemporary values have been altered to seem warmer.

## Conclusion

Being an engineer, looking at data is important to me and with all of the talk about climate change, I wanted to see what the data looks like firsthand.

If you read the "readme.txt" from the site, you will see there are flags next to each temperature measurement. Currently I am reading the flags, but I am not processing that information until I have a better understanding of them. When I refer to "valid" data above, I am ignoring temperatures with a value of -9999 that is defined as missing data.

***
