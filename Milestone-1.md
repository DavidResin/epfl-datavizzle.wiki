* Exploratory data analysis (200 words)  
What viz have you used to gain insights on the data? What are your preprocessing steps, etc? (200 words)  
We queried and exported the data as csv from  the Google BigQuery GDELT dataset, selecting events having the Red Cross as first Actor, and filtered for events with at least 100 mentions, which gave around 2800 events out of 250000 in total. This allowed us to download it as csv directly, the next step is to use the BigQuery JS API and query GDELT dynamically from our code. First we used jupyter notebooks and pandas with matplotlib to get some basic descriptive statistics. We plotted histograms of events over time, to get a sense of the time distribution of the NGO activities. Next we plotted the events with their locations on a world map, which also showed the infamous 'null island', meaning there were also some events with null values in the location present for the data. For these events we decided to exclude them from the map for now, as they make up a negligible fraction of the data.


* design (+principled reasoning) (300 words)  
What are the different visualizations you considered? Did you deviate from your initial proposal? (it’s ok). Justify the design decisions you made using the perceptual and design principles. (300 words min)  

* moodboard, sketches