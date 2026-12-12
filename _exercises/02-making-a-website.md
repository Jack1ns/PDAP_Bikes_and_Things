---
title: "02 Making a website"
order: 2
date: 2026-10-22
skill: "static websites"
---



## Fails

I was unable to make my maps and graphs fit to the page. I'm sure it would have been pretty easy to find out how to fix this but I had to get it done and submit the project, so unfortunately the images included don't look as nice as I was hoping.


<ins>Trying to add a new page:</ins>

I was able to add a new website page file. see [Bike Rack Typology](typology.md)  <-- another fail is now that this link does not work on this page. 

I wanted to make typology another option in the navigation bar at the top of the website since it is pretty important for understanding all of my data. I tried following the instruction: 
```markdown
---
title: "Data Codebook"
permalink: /codebook/    # Optional: gives a clean URL instead of /codebook.html
nav_title: "Codebook"    # Optional: include this only if you want it in the top menu
---

```
I messed around with it a bit in my typology.md file but was unable to figure it out. I then went searching to see where the other options in the navigation bar were being sourced from. That led me to _layouts and into default.html 
I found this line of code and tried to add my own to force it into the navigation bar but still receive an error, so I'm counting this as a fail.
```markdown      
        <li><a href="{{ '/#question' | relative_url }}">1. Question</a></li>
        <li><a href="{{ '/#strategy' | relative_url }}">2. Strategy</a></li>
        <li><a href="{{ '/#data' | relative_url }}">3. Data</a></li>
        <li><a href="{{ '/#findings' | relative_url }}">4. Findings</a></li>
<li><a href="{{ '/racktypology/' | relative_url }}">5. Rack Typology</a></li>
        <li><a href="{{ '/paradata/' | relative_url }}">6. Paradata</a></li>
        <li><a href="{{ '/exercises/' | relative_url }}">7. Exercises</a></li>
```
**Solved**
Right after writing this fail, I went back to the website, and it was fixed. I might not have waited long enough after committing the changes, or it might have been a little issue in the code that I did not notice. 

## Wins

I was able to solve that problem by following the Programming Historian tutorial at ... which helped me get familiar enough with the command line that I could continue to...
