<section id="findings" class="section-block" markdown="1">

## 4. Findings

### 4.1 Bicycle Rack Classification and Design

One of my first challenges was identifying and consistently classifying the different styles of bicycle racks across campus. My original recording sheet did not fully incorporate the different designs that I was observing in the field and the categories were too broad.

This led me to develop my own typology of six different bike rack designs based on their physical characteristics. This classification system became the foundation for much of my later analysis, including estimating parking capacity and comparing the distribution and occupancy of different designs.

[View the complete Bike Rack Typology]({{ '/racktypology/' | relative_url }}), including photographs, descriptions and estimated capacities for each design.

#### Frequency of Bicycle Rack Designs

![Frequency of bicycle rack designs](assets/images/Findings/Graph1_Distribution_of_Designs.png)

*Figure 1. Frequency of bicycle parking location classifications across the 34 surveyed locations.*

Of the 34 bicycle parking locations recorded, the most common classification was the looped wheel rack, recorded at 13 locations. Seven locations contained multiple styles, meaning that not all locations could be represented by a single design.

It is important to note that this graph represents the number of parking locations associated with each classification, rather than the total number of individual bike racks. For example, a location containing several looped wheel racks is counted once. This demonstrates how the way I decided to classify and record the infrastructure influenced what I was able to show in my findings.

### 4.2 Spatial Distribution of Bicycle Parking

One of the things I was interested in looking at was how the different styles of bike racks were distributed across campus. Using the coordinates I collected through KoboToolbox, I was able to use the embedded web map provided in the course template to display my surveyed locations. Each marker includes information about the location and its recorded characteristics, including second visits where applicable.

{% include map.html
   data="BikeRacks"
   caption="Interactive map of surveyed bicycle parking locations at Carleton University (click markers for details)." %}

I then used ArcGIS Pro to create more detailed maps that allowed me to visualize different aspects of the data I collected.

#### Distribution of Bike Rack Designs

![Spatial distribution of bicycle rack designs](assets/images/Findings/Map1_Rack_Designs.png)

*Map 1. Spatial distribution of the different bicycle rack classifications.*

The looped wheel rack was found throughout much of campus, while some of the less common designs appeared to be more concentrated in particular areas. For example, both of the locations classified as staggered post racks were located in the northern part of campus. I was interested in whether these differences might reflect different periods of development around campus. However, without knowing when the racks were installed, it is difficult to establish a chronology based on their designs alone.

#### Distribution of Bicycle Parking Capacity

[View Map 2 — Distribution of Bike Rack Capacity (PDF)](assets/Map2_BikeRackCapacity.pdf)

<!-- If I export Map 2 as a PNG and upload it to assets/images/Findings/, I can replace the PDF link above with:
![Distribution of bicycle parking capacity](assets/images/Findings/Map2_BikeRackCapacity.png)
-->

*Map 2. Estimated bicycle parking capacity at surveyed locations, represented by differently sized circles.*

Parking capacity was distributed unevenly across campus. The largest recorded location, near Athletics, was estimated to accommodate 112 bicycles, while several smaller locations had a capacity of only two bicycles. This made me consider how the function of the surrounding buildings and the movement of people around campus might influence the amount of cycling infrastructure provided.

These maps represent the locations I surveyed, rather than a complete inventory of every bike rack on campus. Capacity is also based on my own estimates rather than official manufacturer specifications. One location had missing capacity data and could not be represented by a capacity value.

### 4.3 Observed Use of Bicycle Infrastructure

#### Occupancy by Rack Design

After estimating the capacity of the different parking locations, I wanted to explore whether certain styles of bike racks appeared to be used more than others. I calculated occupancy by dividing the number of bicycles observed by the estimated capacity of the location. I then compared the average occupancy of the different classifications using the first visits with valid capacity data (33 locations).

![Average observed occupancy by bicycle rack design](assets/images/Findings/Graph2_Occupancy_by_design.png)

*Figure 2. Average observed occupancy by bicycle parking location classification. The sample size for each category is shown in brackets.*

The rectangular rack category had the highest observed average occupancy at 25%, followed by locations containing multiple styles at 20.9% and diamond wheel racks at 20.2%. However, the rectangular rack category was only represented by one surveyed location. The looped wheel rack, which was the most common classification, had an average observed occupancy of 15.3% across the 12 locations with valid capacity data.

Although there are differences between the categories, I cannot necessarily conclude that cyclists prefer one design over another. The location, accessibility, surrounding buildings and time of observation could all have influenced how many bicycles were present. The differences in the number of locations within each category also make some of these comparisons difficult.

#### Occupancy and Shelter

I also wanted to explore whether covered bicycle parking locations appeared to be more heavily used than uncovered locations.

![Average occupancy by parking shelter](assets/images/Findings/Graph4_Occupancy_compared_to_shelter.png)

*Figure 3. Average observed occupancy at covered and uncovered bicycle parking locations, using 33 first visits with valid capacity data.*

Covered parking locations had an average observed occupancy of 20.8% compared to 15.5% at uncovered locations, a difference of 5.3 percentage points. Considering that I collected my data during the colder months, I thought that protection from the weather might influence where people choose to park. However, this is only a descriptive comparison and does not establish whether shelter itself caused the difference.

![Sheltered bicycle racks and public accessibility](assets/images/Findings/Map4_Sheltered_and_Private_BikeRacks.png)

*Map 4. Distribution of sheltered and uncovered parking locations, also identifying secure bicycle compounds with restricted access.*

I also mapped shelter alongside restricted-access parking. This made me think about how accessibility is not just a question of whether a bike rack exists, but also whether cyclists are able to use it. Some of the infrastructure recorded may not be available to everyone, which is worth considering when interpreting parking capacity across campus.

### 4.4 Locks as Material Traces of Human Activity

Throughout my fieldwork, I noticed that many bike racks had locks attached to them even when there were no bicycles present. This interested me because the locks could provide evidence of human activity that would not have been captured if I had only recorded the bicycles present at the time of my survey.

Across my 34 first-visit observations, I recorded 153 bicycles parked at the racks and 42 locks left behind. At Pigiarvik, Loeb and the Nideyinàn Bookstore, locks were present despite there being no bicycles parked at those surveyed racks during my initial observations.

#### Parking Capacity and the Presence of Locks

I wanted to investigate whether larger bicycle parking locations were more likely to have locks left behind. To explore this, I divided the locations into two categories based on the median estimated capacity of 15 bicycles. Smaller locations had a capacity of 15 bicycles or fewer, while larger locations had a capacity greater than 15. I then conducted a chi-squared test in Excel using 33 first-visit observations with valid data.

![Presence of locks by parking capacity](assets/images/Findings/Graph3_Left_Locks_Based_on_Capacity.png)

*Figure 4. Percentage of smaller and larger bicycle parking locations with at least one lock left behind.*

Although 50% of larger parking locations had locks present compared to 35.3% of smaller locations, the chi-squared test did not produce a statistically significant result (χ² = 0.730, df = 1, p = 0.393). This means that I did not find enough statistical evidence to establish an association between the two categories, rather than proving that no relationship exists.

![Bike rack capacity compared to locks left behind](assets/images/Findings/Map3_bike_rack_capacity_vs_locks_left.png)

*Map 3. Estimated bicycle parking capacity represented by circle size, alongside the recorded number of locks left behind.*

Mapping these two variables together allowed me to explore their relationship spatially. The location with an estimated capacity of 112 bicycles had 16 locks left behind, whereas another location with an estimated capacity of 100 bicycles had no locks left behind. Larger parking facilities did not consistently contain more locks.

This investigation made me think more about the different types of material evidence that can be used to understand how people interact with their surroundings. Locks provide another perspective on cycling activity, although I cannot determine from my observations alone how long a lock had been there, why it was left or who it belonged to.

### 4.5 Exploring Relationships Through Network Analysis

Following our November 9 lecture on archaeological and social networks, I wanted to explore whether network analysis could help me understand relationships within my dataset.

#### First Attempt: Transportation Routes

My first attempt involved creating a bipartite network connecting bicycle parking locations to the different types of transportation routes I recorded nearby. I used Power Query in Excel to transform my recorded presence and absence values into a source-target CSV file, which I then imported into Network Navigator.

<!-- NETWORK IMAGE TO ADD AFTER UPLOADING:
![Initial transportation route network](assets/images/Findings/route_network.png)
-->

The network contained 33 parking locations, three recorded route types and 52 relationships. Although I was able to successfully create the network, I found it difficult to get much meaningful information out of it. Walking paths were associated with almost every parking location, resulting in a network dominated by a small number of route types. No bicycle path connections were recorded in the edge list, but this does not mean that there are no cycling paths on campus.

I also realized that the relationships I was representing were recorded associations with nearby route types rather than actual journeys taken by cyclists. This made me reconsider what the nodes and connections within my network should represent.

#### Second Attempt: Material Traces and Characteristics

I then developed a second bipartite network using 13 recorded material traces and characteristics, including locks, visible damage, shelter, accessibility barriers and other physical evidence. I excluded daily ground conditions because my observations were collected on only a small number of days and would be influenced by the weather at the time of the survey.

<!-- NETWORK IMAGE TO ADD AFTER UPLOADING:
![Bipartite network of parking locations and recorded characteristics](assets/images/Findings/material_trace_network.png)
-->

The second network contained 26 parking locations, 13 characteristics and 69 relationships. Eight surveyed locations were not represented because they had no confirmed connections to the selected characteristics. These locations were still retained in the underlying binary dataset.

| Network metric | Result |
|---|---:|
| Parking location nodes | 26 |
| Characteristic nodes | 13 |
| Edges | 69 |
| Average degree of parking locations | 2.65 |
| Bipartite network density | 20.41% |

#### Network Projections and Co-occurrence

I also experimented with the projection options in Network Navigator. By projecting the network onto bicycle parking locations, I could connect locations that shared at least one recorded characteristic. By projecting it onto the characteristics instead, I could explore which characteristics occurred together at the same parking locations.

<!-- NETWORK IMAGE TO ADD AFTER UPLOADING:
![Projection of material traces and characteristics](assets/images/Findings/material_trace_projection.png)
-->

The material characteristic projection contained 13 nodes and 44 edges using a minimum of one shared location. Signs and barriers were connected to 11 other characteristics, while locks and covered parking were each connected to 10. These connections indicate co-occurrence, rather than one characteristic causing another.

<!-- NETWORK IMAGE TO ADD AFTER UPLOADING:
![Adjacency matrix of material characteristics](assets/images/Findings/material_trace_matrix.png)
-->

One particularly interesting observation was that all three locations where I recorded worn grass or disturbed dirt also had visible rack damage. These were two surveyed locations near Herzberg Laboratories and one near the Minto Building. I thought these traces might be related to repeated interactions with the infrastructure and its surroundings, although I do not have enough evidence to determine their cause.

This exercise helped me understand that creating a network is not necessarily the difficult part of network analysis. Deciding what the nodes and relationships represent is arguably more important, as these decisions influence the patterns that become visible. My second network was more useful for my research question because it allowed me to explore relationships between material characteristics rather than just nearby transportation routes.

### 4.6 Changes Between Observations

Although most parking locations were only visited once, I returned to four locations during my fieldwork.

| Location | Bicycles: first visit | Bicycles: second visit | Locks: first visit | Locks: second visit |
|---|---:|---:|---:|---:|
| Pigiarvik | 0 | 2 | 3 | 3 |
| Loeb | 0 | 9 | 1 | 2 |
| Herzberg Laboratories | 2 | 9 | 1 | 1 |
| Nicol Building | 4 | 4 | 0 | 0 |
| **Total** | **6** | **24** | **5** | **6** |

The differences between these observations made me realize how difficult it can be to interpret the use of bicycle infrastructure from a single visit. Across the four revisited locations, I recorded 6 bicycles during the first visits and 24 during the second visits, while the number of locks changed from 5 to 6.

This relates to our discussions in class about human duration and how different material objects persist for different lengths of time. While the racks themselves remained relatively stable, the bicycles present could change considerably between visits. Locks may sometimes provide a more persistent trace of activity, although I cannot confirm that the same individual locks were present on both visits.

Had I visited these locations at different times, I might have developed a very different understanding of how they were being used. This was one reason I chose to use first visits for most of my quantitative comparisons while retaining the return visits for additional interpretation and the interactive map.

### 4.7 Overall Findings and Limitations

Throughout this project, I began to look at bicycle racks differently. Rather than simply seeing them as infrastructure that allows people to park their bicycles, I began considering them as material objects that contain evidence of human activity and interactions with the built environment.

The design and distribution of bike racks provide some insight into how bicycle parking has been organized across campus, while locks, damage and other physical traces offer different ways of exploring how people interact with these spaces. I also began to think of bike racks as points of transition between cycling and walking, although I did not directly observe or track people's movements.

There are limits to what I can conclude because my capacity values were estimates, the observations were made at different times and dates, and I did not systematically revisit all locations. I also do not know the installation dates of the racks or the reasons why individual cyclists chose particular parking locations.

I think one of the most important things I learned was how much my own decisions influenced the results. The categories I developed, the information I chose to record, the times I visited locations and the methods I used to represent the data all influenced the patterns I was able to identify. In some cases, such as the first network, the method worked but did not tell me much about my research question. This made me reconsider the data I was using and the relationships I was trying to explore.

A more detailed explanation of my research process, decisions, mistakes and limitations can be found in my [Paradata and Methodological Reflection]({{ '/paradata/' | relative_url }}).

</section>
