---
title: "Communicating Findings"
---

# {{ site.title }}

*A one-page research report. See [Paradata](paradata.md) for methodological choices, issues, and implications, and [Practice Exercises](exercises.md) for skill-building logs.*

<section id="question" class="section-block" markdown="1">

## 1. Research Question

**What can the design, distribution and material traces of bike racks show about the relationship between cyclists and the environment design at Carleton University?**

As someone who uses biking as my main form of transportation, i have familiarized myself with a lot of the different bike racks around Carleton's campus. But until this project i never really thought about what the thing i was locking up to everyday could tell us about people and how they are interacting with the surroundings. 

I wanted to look at bike racks not only as a pieces of the infrastructure but also as objects that people are interacting with. I am thinking that their design, location, conditions and surrounding material traces might be able to give hints into how people are and have been using these spaces. Bike racks dont just define a parking space they are also transition points between biking and walking connecting the different movement possibilities and combinations around campus.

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
- Photographs and other observation that might not have been included in the sheet

The recording sheet incorporated as much info as i could think of in order to keep possibilities and potential observations open. 
The sheet went through a couple changes as i was collecting data. The biggest thing i realized after its first use was how i had not classified the and researched the actual characteristics of the bike racks themselves before creating the recording sheet. This ended up being a really useful realization and made me create my own classification system based on what i was observing in the field. 

This issue made me think back to the gravestone recording from billings bridge with how detailed the recordings were showing how important it is to have consistent and detailed categories when recording. 
</section>

<section id="data" class="section-block" markdown="1">

## 3. Data Collection & Transformation

My reviewed dataset has 38 observations over 34 different bicycle parking locations, this includes return visits. 

The data i collected through Kobo Toolbox needed a couple transformations before it could be used for the finale analysis work. I had to fix coordinate issues i ran into, fix earlier entries that adding new entries to the toolbox brought up and fixing bike capacity estimates.  

I then used excel to help organize and sort everything and create some graphs as well. I also used excel to calculate occupancy of racks and tried calculating the chi-squared test. With excel i also was able to transform the data into CSV files so that i could use the data in the interactive map and network analysis.

Both the original and processed datasets are in the GitHub repository. A more in depth explanation of the decisions, difficulties and limits i had with this data can be found in paradata. 
Describe the raw data collected ([`data/raw/`]({{ site.github.repository_url }}/tree/{{ site.github.source.branch | default: 'main' }}/data/raw)) and how your transformation workflow ([`scripts/`]({{ site.github.repository_url }}/tree/{{ site.github.source.branch | default: 'main' }}/scripts)) produced [`_data/findings_summary.csv`]({{ site.github.repository_url }}/blob/{{ site.github.source.branch | default: 'main' }}/_data/findings_summary.csv).

</section>

<section id="findings" class="section-block" markdown="1">

## 4. Findings


<h3>T01 — Looped Wheel Rack</h3>

<div style="display: flex; gap: 20px; align-items: flex-start; flex-wrap: wrap;">

  <div style="flex: 1; min-width: 240px;">
    <img src="assets/images/typology/T01_looped_wheel.png"
         width="400"
         alt="Looped wheel bike rack">

    <p><em>Figure 1. Looped wheel rack.</em></p>
  </div>

  <div style="flex: 1; min-width: 240px;">
    <p><strong>Estimated capacity:</strong> 5, 7 or 8 bicycles.</p>

    <p><strong>Physical characteristics:</strong> Add your description here.</p>

    <p><strong>Observations:</strong> Add your fieldwork observations here.</p>
  </div>

</div>

<hr>


<h3>T01 — Looped Wheel Rack</h3>

<img src="assets/images/typology/T01_looped_wheel.png"
     width="400"
     alt="Looped wheel bike rack">

Communicate your findings in this section. 

You might also wish to create a table summarizing your findings; the table below is generated automatically from `_data/findings_summary.csv` which you can modify as appropriate. If you don't want the table, delete its html from `index.md`:

<table>
  <thead>
    <tr>
      <th>Category</th>
      <th>Count</th>
      <th>Key Observation</th>
    </tr>
  </thead>
  <tbody>
    {% for row in site.data.findings_summary %}
    <tr>
      <td>{{ row.category }}</td>
      <td>{{ row.count }}</td>
      <td>{{ row.observation }}</td>
    </tr>
    {% endfor %}
  </tbody>
</table>

<!-- To add a chart uploaded to assets/images/, uncomment and update the filename:
![Chart description]({{ '/assets/images/my-chart.png' | relative_url }})
-->

</section>

<!-- To add a 3d model on any of the .md pages, copy and paste this line (uncommented of course) where you want it:

{% include model-viewer.html
   file="your_model_file.glb"
   alt="3D scan of a human thoracic vertebra (T5 or T6)"
   caption="Figure 1: Interactive 3D mesh of human thoracic vertebra T5/T6 (drag to rotate, scroll to zoom)." %}

-->
