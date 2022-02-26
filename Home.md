# Welcome to the ClimateHistory wiki!

This is a simple Windows command line program to import climate history data from a folder on your computer and to generate a comma separated value (CSV) file which can be opened with Excel. When the program is executed without any parameters, usage information is displayed:

> ![image](https://user-images.githubusercontent.com/44687173/155847064-296e369d-8f87-4835-968a-8983323e5646.png)

## How to Download Data

The data can be accessed via from the U. S. Historical Climate Network (USHCN):

> [U. S. Historical Climate Network (USHCN)](https://www.ncei.noaa.gov/pub/data/ushcn/v2.5/)

The page looks like this:

> ![image](https://user-images.githubusercontent.com/44687173/155847493-81669250-5255-49f3-9481-8b0de703492a.png)

Choose a working folder on your computer to download the files:

1. The file "ushcn-v2.5-stations.txt" lists all of the stations being used in the data files and their locations. Click on the link to that file to open it with your web browser and then save it to your working folder.
1. The data files are archived as .tar files inside of a .gz (gzip) file, which requires two extractions: extracting the .tar file from the .gz file and then extracting the data folders from the .tar file. I use a free utility called 7-Zip to do both extractions, but there are numerous utilities which can be used.
1. 
