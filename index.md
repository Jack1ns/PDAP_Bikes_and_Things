---
title: "Communicating Findings"
---

# {{ site.title }}

*A one-page research report. See [Paradata](paradata.md) for methodological choices, issues, and implications, and [Practice Exercises](exercises.md) for skill-building logs.*

<section id="question" class="section-block" markdown="1">

## 1. Research Question

**What can the design, distribution and material traces of bike racks show about the relationship between cyclists and the environment design at Carleton University?**

As someone who uses biking as my main form of transportation, I have familiarized myself with a lot of the different bike racks around Carleton's campus. But until this project i never really thought about what the thing I was locking up to every day could tell us about people and how they are interacting with the surroundings. 

I wanted to look at bike racks not only as pieces of the infrastructure but also as objects that people are interacting with. I am thinking that their design, location, conditions and surrounding material traces might be able to give hints into how people are and have been using these spaces. Bike racks dont just define a parking space; they are also transition points between biking and walking, connecting the different movement possibilities and combinations around campus.

</section>

<section id="strategy" class="section-block" markdown="1">

## 2. Data Collection Strategy & Tool

For this project i wanted to make a recording sheet with Kobo Toolbox like we experimented with and used at billings bridge to collect information about bike parking spots across Carleton University.

Explain how you designed and built your collection strategy/tool (stored in [`tools/`]({{ site.github.repository_url }}/tree/{{ site.github.source.branch | default: 'main' }}/tools)).

My recording sheet was designed to collet info about: 

- Location and surrounding buildings
- Bike rack design and their estimated capacity
- Accessibility
- Number of bikes parked and locks left behind
- the physical condition and other traces around the racks
- Photographs and other observations that might not have been included in the sheet

The recording sheet incorporated as much info as I could think of in order to keep possibilities and potential observations open. 
The sheet went through a couple of changes as I was collecting data. The biggest thing I realized after its first use was how I had not classified and researched the actual characteristics of the bike racks themselves before creating the recording sheet. This ended up being a really useful realization and made me create my own classification system based on what I was observing in the field. 
For the bike rack typology, see [Bike Rack Typology](typology.md).

This issue made me think back to the gravestone recording from billings bridge with how detailed the recordings were showing how important it is to have consistent and detailed categories when recording. 
</section>

<section id="data" class="section-block" markdown="1">

## 3. Data Collection & Transformation

My reviewed dataset has 38 observations over 34 different bicycle parking locations; this includes return visits. 

The data I collected through Kobo Toolbox needed a couple of transformations before it could be used for the final analysis work. I had to fix coordinate issues I ran into, fix earlier entries that adding new entries to the toolbox brought up and fix bike capacity estimates.  

I then used Excel to help organize and sort everything and create some graphs as well. I also used Excel to calculate occupancy of racks and tried calculating the chi-squared test. With Excel I also was able to transform the data into CSV files so that I could use the data in the interactive map and network analysis.

Both the original and processed datasets are in the GitHub repository. A more in-depth explanation of the decisions, difficulties and limits I had with this data can be found in paradata. 
Describe the raw data collected ([`data/raw/`]({{ site.github.repository_url }}/tree/{{ site.github.source.branch | default: 'main' }}/data/raw)) and how your transformation workflow ([`scripts/`]({{ site.github.repository_url }}/tree/{{ site.github.source.branch | default: 'main' }}/scripts)) produced [`_data/findings_summary.csv`]({{ site.github.repository_url }}/blob/{{ site.github.source.branch | default: 'main' }}/_data/findings_summary.csv).

</section>

<section id="findings" class="section-block" markdown="1">

## 4. Findings

### 4.1 Bicycle Rack Classification and Design

One of my first challenges I had was identifying and being able to classify the different styles of bike racks across campus in an organized and simple way. I had first included a recording sheet that did not fully incorporate the different types of racks around campus and was far too broad. 

This made me want to develop my own typology of the six different bike rack designs seen around campus and based on their characteristics. This classification system became the base for a lot of my later analysis with things like estimating the parking capacity and comparing the distribution of occupancy. 

See the typology here: [Bike Rack Typology](typology.md).

### Frequency of Bicycle Rack Design

From the 34 bike rack locations recorded, the most common design was the looped wheel rack, being recorded at 13 different locations excluding locations with multiple styles. 7 of the locations had multiple styles, meaning not all locations could be equally represented as just one design. 

In the graph, it is representing the number of surveyed parking locations associated with each classification and not the total number of each bike rack. 

![Chart description](/assets/images/Findings/Graph1_Distribution_of_Designs.png)


### 4.2 Spatial Distribution of Bicycle Parking

One of the things I was interested in looking at was how different styles of bike racks were distributed across campus. Using coordinates I collected through Kobo Toolbox, I was able to put the points into the embedded web map code to make an interactive map of all of the racks I collected data on across campus and included their characteristics. 


{% include map.html
   data="BikeRacks"
   caption="Interactive map of surveyed bicycle parking locations at Carleton University _data/BikeRacks.csv (click markers for details)." %}

I then used ArcGIS Pro to create more detailed maps that let you visualize the different details of the data collected.

### Distribution of Bike Rack Designs
![Spatial distribution of bicycle rack designs](assets/images/Findings/Map1_Rack_Designs.png)
*Map 1. Spatial distribution of the different bicycle rack classifications.*

The looped wheel rack was found all over campus, but other styles that were less common appeared in more concentrated areas. I am interested in whether the differences show the different time periods in which development around campus happened. It is hard to determine such a thing without having the rack installation dates.

#### Distribution of Bicycle Parking Capacity
![Distribution of bicycle parking capacity](assets/images/Findings/Map3_bike_rack_capacity_vs_locks_left.png)
*Map 2. Estimated bicycle parking capacity at surveyed locations, represented by differently sized circles.*

This map helps show how parking capacity of racks is unevenly distributed across campus. The largest location is near athletics and could hold roughly 112 bicycles, with some of the smallest locations only being able to hold two bikes. This is a good look into how the potential movement of people around campus might influence the style and amount of biking infrastructure seen in specific locations. 

These maps also only represent the locations i surveyed, instead of a complete look at every rack on campus. Capacity has also been based on my estimates made from typology data.

### 4.3 Observed Use of Bicycle Infrastructure

#### Occupancy by Rack Design

I wanted to look at if styles of bike racks were used more than others. I calculated occupancy by dividing the number of bicycles seen at racks by my estimated capacity. I then compared the occupancy of the different styles using the first visits with the capacity data (33 locations).

![Average observed occupancy by bicycle rack design](assets/images/Findings/Graph2_Occupancy_by_design.png)
*Figure 2. Average observed occupancy by bicycle parking location style. The sample size for each category is shown in brackets.*

The rectangle rack had the highest occupancy at 25%, then the locations with multiple styles at 20.9% and the diamond wheel racks had 20.2%, but it must be noted that the rectangular rack category is only being represented by one location. The most common style (looped wheel rack) had an average observed occupancy of 15.3% over 12 locations. 

Without more data and a longer period of observation recording, it is hard to actually say if bikers prefer one style over another. It is also hard to say because all these other variables like the locations, accessibility, nearby buildings, and the time the observations were made could influence how many bikes are there at a given time.

#### Occupancy and Shelter

I also wanted to look into if covered bike rack locations looked to be more used than uncovered locations.

![Average occupancy by parking shelter](assets/images/Findings/Graph4_Occupancy_compared_to_shelter.png)
*Figure 3. Average observed occupancy at covered and uncovered parking locations, using 33 first visits.*

Covered racks had an average occupancy of 20.8% compared to 15.5% at uncovered locations, which is a 5.3 percent difference. Since I collected my data later in the year, I thought it would influence where people parked a lot more. 

![Sheltered bicycle racks and public accessibility](assets/images/Findings/Map4_Sheltered_and_Private_BikeRacks.png)
*Map 4. Distribution of sheltered and uncovered Bike Parking locations, showing secure bicycle compounds with restricted access.*

I also decided to map covered and uncovered locations as well as highlight which locations are secure bicycle compounds. This helps show how accessibility comes into play and how bike racks can exist but people might not be able to access them. 


### 4.4 Locks as Material Traces of Human Activity

During my recordings, I noticed a lot of bike racks that had old locks attached to them. This was something I've always noticed, but when thinking in terms of this project, it's a record of human activity at that site. Some of these locks appeared to be really old as well. 

Over the 34 first visits I had to bike racks, I recorded 153 bikes parked and 42 locks left behind. 

#### Parking Capacity and the Presence of Locks

I wanted to look into whether larger bike parking areas were more likely to have locks left behind. To look into this, I would have to divide the locations into categories based on the estimated capacity I gave them. I found the median of 15 bikes and made one smaller and larger group with the smaller locations having less than 15 bikes and the larger having more than 15 bike capacity. I then incorporated the chi-squared test in Excel using the first 33 bike-visit data points.

![Presence of locks by parking capacity](assets/images/Findings/Graph3_Left_Locks_Based_on_Capacity.png)
*Figure 4. Percentage of smaller and larger bike parking locations*

My findings showed that 50% of larger bike rack locations had locks around compared to 35.3% of the smaller locations. The chi-squared test unfortunately did not produce statistically significant results (χ² = 0.730, df = 1, p = 0.393). these results show that there is not enough statistical evidence to define an association between these categories.

![Bike rack capacity compared to locks left behind](assets/images/Findings/Map3_bike_rack_capacity_vs_locks_left.png)
*Map 3. Bike rack parking capacity represented by circle size, and the recorded number of locks left behind.*

Mapping these two data points together let me look into the relationship between the two. Looking at the location with a capacity of 1112 bikes had 16 locks left behind, but other locations with a capacity of 100 had no locks left behind. It was interesting to see that larger parking spaces did not directly relate to locks left behind. 

### 4.5 Exploring Relationships Through Network Analysis

After the November 9 lectures and practices on archaeological and social networks, I wanted to look into whether the network analysis tool could help show any relationships within my datasets.

#### First Attempt: Transportation Routes
the first network i tried was wih connecting bike parking locations to the different types of transportation they were close to. I used Power Query function in Excel to change my data into a CSV file to make sure it was in the right format to upload into the Network Navigator. 

![Initial transportation route network](assets/images/Findings/route_network.png)

The network contained 33 parking locations, three recorded route types and 52 relationships. Even though I was able to make a network i realized that this network did not actually provide me with much useful information that wasn't already observable with a graph because walking paths were associated with most parking locations. because of this the network was made up of a small amount of route types. 

#### Second Attempt: Material Traces and Characteristics

After the first attempt and realizing that I needed more connections, I made another network using 13 material traces and characteristics that I had recorded. I used locks, damage, accessibility barriers, and other physical evidence, but I did not use my daily ground conditions because I realized I did not do enough observations for that to make or be a significant variable and connection. 

![network of parking locations and recorded characteristics](assets/images/Findings/material_trace_network.png)

The second network had 26 parking locations, 13 characteristics and 69 relationships. I did not include 8 of my recorded locations because they did not make any connections. 

| Network metric | Result |
|---|---:|
| Parking location nodes | 26 |
| Characteristic nodes | 13 |
| Edges | 69 |
| Average degree of parking locations | 2.65 |
| Bipartite network density | 20.41% |

#### Network Projections and Co-occurrence

I also messed around with projecting based on characteristics. I projected the network onto bicycle parking locations. This let me look at which characteristics happened together at the same parking location. 

![Projection of material traces and characteristics](assets/images/Findings/material_trace_projection.png)

This projection had 13 nodes and 44 edges, and each one had at least one shared connection. Signs and barriers had connections to 11 other characteristics, and locks and the covered parking locations both had 10 connections. 

![Adjacency matrix of material characteristics](assets/images/Findings/material_trace_matrix.png)

These networks made some interesting connections: all three locations that had worn grass and dirt also had rack damage. This happened at two locations near Herzberg Laboratories and one near the Minto Building. 

These networks I made and the different data sets I used made me realize that the most important part of a network is actually deciding which relationships should be included because they influence the final results and patterns that are shown. The second network I made was way more useful for my research question, and it let me look into the relationships between material characteristics instead of just nearby transportation routes, which were pretty obvious without needing a network.

### 4.6 Changes Between Observations

even though most of my observations did not include return visits i tried to return to a couple of them. 

| Location | Bicycles: first visit | Bicycles: second visit | Locks: first visit | Locks: second visit |
|---|---:|---:|---:|---:|
| Pigiarvik | 0 | 2 | 3 | 3 |
| Loeb | 0 | 9 | 1 | 2 |
| Herzberg Laboratories | 2 | 9 | 1 | 1 |
| Nicol Building | 4 | 4 | 0 | 0 |
| **Total** | **6** | **24** | **5** | **6** |

The changes between my observations helped me see how difficult it can be to actually understand the use of bicycle infrastructure from just one visit. Over the revisited locations i recorded 6 bicycles during my first visits and then 24 on my second visit. And the number of locks changed from 5 to 6.

This is why I stuck with my first visits throughout most of my data analysis because of how different each visit can be. 

### 4.7 Overall Findings and Limitations

During this project I began to look at bike racks a bit differently. Instead of just seeing them as a part of infrastructure on campus that is just a thing that lets people park their bikes at i started to look at them as more of objects that have evidence of human activity and their interaction with campus's built environment. 

The design and distribution of bike racks give a good look at how bike parking has been organized across the campus with things like locks, damage and other physical traces; they all give different ways of seeing how people interact in these spaces. This also made bike racks appear as a point of transition between biking and walking, and although I was not able to actually track people's movements, it still showed good evidence of how people move.

Unfortunately, my conclusions are a bit limited because of how thoroughly my data was recorded with things like recordings being done at different times and dates, and I was unable to actually revisit all the locations. It would also have helped if I could have found the dates at which bike racks were being installed or interviewed cyclists to get a closer understanding of why a biker might pick one location over the other. 

I think one of the biggest things I learnt was how much my design choices influenced results. The categories I made with the information that I recorded and the times I visited all influenced my final data and somewhat limited the findings I was able to have. In some cases like the first network, I made it work successfully, but the final results just didn't tell me enough information to be useful for my research question. This made me realize that some of the data I decided to include could have been recorded in a more thorough way and been directed towards my research question better. 

A closer look at my explanation and of my processes, decisions, mistakes and the limitations I experienced in this process can be seen in my [Paradata]({{ '/paradata/' | relative_url }}). section


