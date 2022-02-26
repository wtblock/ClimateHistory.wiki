# CClimateYear Class
This class is a collection of CStationYear objects representing all of the readings for all of the stations in a single year.

## Class Image

> ![image](https://user-images.githubusercontent.com/44687173/155828357-9ff48f85-179f-465d-b7c2-90bd22a92acf.png)

## Major Properties

The following are some of the properties or member variables that contain the climate data for a single year.

### Member Variable Collections

There are three collections of temperature representing Maximum, Minimum, and Average temperatures from the .tmax, .tmin, and .tavg files respectively. Each of these is a keyed collection of CStationYear objects organized by station ID names. These collections are implemented using the template CKeyedCollection<KEY, TYPE>, where KEY is the Station ID Name, and the type is the CStationYear class: 

> ![image](https://user-images.githubusercontent.com/44687173/155829237-8dba3281-74eb-469c-a378-7d618e256f7e.png)

These are the member variables containing the temperature readings:

> m_Maximums contains maximum temperature readings.

> m_Minimums contains minimum temperature readings.

> m_Averages contains average temperature readings.

There is also an array that contains pairs of numbers where the first number is a temperature limit, and the second number is the number of readings that exceeded that limit. The limits start at 90 degrees F and progress in 5-degree increments. This information is stored in the GreaterCounts property.

### Temperature Properties

There are three properties representing the average of all of the station data for that year:

> Average property is the average temperature for the year.

> Maximum property is the average maximum temperature for the year.

> Minimum property is the average minimum temperature for the year.

### Station Properties

> AvgStations property is the number of average temperature CStationYear objects.

> MaxStations property is the number of maximum temperature CStationYear objects.

> MinStations property is the number of minimum temperature CStationsYear objects.

### Reading Properties

> AvgReadings property is the number of valid (non-missing) average temperature readings.

> MaxReadings property is the number of valid (non-missing) maximum temperature readings.

> MinReadings property is the number of valid (non-missing) minimum temperature readings.

### The Year Property

This is the property that defines what year all of the above data was collected in.

***


