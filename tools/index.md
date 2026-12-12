---
title: "Tools and Data Collection"
---

# Data transformation and analysis 

## 1. Cleaning the data

I exported my data from KoboToolbox into Excel and kept the [original data](raw/) and [reviewed data](processed/). At the start, some edits I made did not show up in my exported file, so I had to review and manually edit some of the data myself. I also had to go in and correct locations myself and made a more consistent [classification system](../typology.md).

My reviewed data set contains 38 observations at 34 different locations. I ended up mostly using my first visits for my analysis so that the returned locations didn't mess data up because I did not record a returned visit for everything. BR07 I ended up classifying as multiple styles, BR015 got fixed to BR15, and then I had a duplicate of BR21 at the health science building and just changed it to BR34. I also must have forgotten to take the capacity at the Health Science building, so I ended up excluding it from most of my capacity calculations.

## 2. Capacity, frequency and occupancy

I estimated the capacity of each rack design and multiplied it by the number of units and added the capacities together and also did this for mixed locations. 

I used Excel PivotTables to count locations by rack style and compare their occupancy. And for my frequency graph, it counts parking locations instead of individual racks. I used pivot tables because they let me easily pick and choose what data I wanted to use from my main data set, which in itself was very overwhelming to look at. Without pivot tables, lots of my data manipulation would have taken days to do. 

To calculate the occupancy I used the following equation and also accounted for locations that didnt have any data: 

**Occupancy (%) = (bikes observed / estimated capacity) × 100**

```excel
=IF(OR(N2="",N2<=0,AD2=""),"",AD2/N2)
```

I also made the results appear as a percentage. N was the capcity and AD was how many bikes were parked there. I also used count numbers to exclude any rows that had no results making 33 locations with occupancy results

## 3. Chi-squared test 

For this test I wanted to see if larger parking locations were more likely to have locks left behind. i found the capacity median of 15 spaces and made the smaller = 15 or less, and large = 15 or more and made if there were locks there a yes or no. 

I made a small table using pivot tables again to help look at the capacity 

| Capacity | No locks | Locks present | Total |
| --- | ---: | ---: | ---: |
| Larger | 8 | 8 | 16 |
| Smaller | 11 | 6 | 17 |
| Total | 19 | 14 | 33 |

**Expected count = row total × column total / grand total**

**Chi-squared = sum of (observed − expected)² / expected**

```excel
=CHISQ.TEST(B5:C6,B12:C13)
=SUMPRODUCT((B5:C6-B12:C13)^2/B12:C13)
```
I got χ² = 0.730, df = 1 and p = 0.393, so unfortunately I did not have enough data evidence to reject the null hypothesis at 0.05. 

## 4. Mapping

For my interactive map I made _data/BikeRacks.csv with the columns name, lat, lon and description. i had one point per location and also manually added the return visit information into the descriptions of locations with return visits. I used the map code that we were given to display this map.

To make my maps in ArcGIS, I imported and used my x and y coordinates as a point. This imported all of my data into ArcGIS, allowing me to mess around with it and see what variations of data i could display and I was able to change points using different styles of symbology. I made three static maps doing this. 

## 5. Network analysis

The hardest part about this was to transform the data. I first used the 1 and 0 columns from KoboToolbox data. I used an Excel power query, selecting Rack ID and unpivoted the other columns, then was able to filter out the 0s so that I only had 1s highlighted. I also renamed the columns to source and target and was then able to import it into the network navigator. This took a lot of trial and error to do, but luckily I have done similar stuff in the past when working with mapping software. 

I then decided to use my material traces and characteristics and did a similar thing to the last network analysis but with more variables. 

## Sources 
- September 21 and 28, November 2 and 9 HIST3000A lectures (classification, GIS, statistics and networks).
- [Microsoft Excel — PivotTables](https://support.microsoft.com/en-us/excel/get-started/create-a-pivottable-to-analyze-worksheet-data), [CHISQ.TEST](https://support.microsoft.com/en-us/excel/functions/chisq-test-function) and [Power Query unpivoting](https://support.microsoft.com/en-us/excel/unpivot-columns-power-query).
- [Esri — XY coordinate data](https://pro.arcgis.com/en/pro-app/3.5/help/mapping/layer-properties/add-x-y-coordinate-data-as-a-layer.htm).
- [Network Navigator](https://networknavigator.jrladd.com/) and the course website.





