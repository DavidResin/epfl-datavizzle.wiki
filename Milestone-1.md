* Exploratory data analysis (200 words)  
What viz have you used to gain insights on the data? What are your preprocessing steps, etc? (200 words)  
We queried and exported the data as csv from  the Google BigQuery GDELT dataset and first used jupyter notebooks and pandas with matplotlib to get some basic descriptive statistics. We plotted histograms of events over time, to get a sense of the time distribution of the NGO activities. Next we plotted the events with their locations on a world map, which also showed the infamous 'null island', meaning there were also some events with null values in the location present in the data. For these events we decided to exclude them from the map for now, as they make up a negligible fraction of the data.


* design (+principled reasoning) (300 words)  
What are the different visualizations you considered? Did you deviate from your initial proposal? (it’s ok). Justify the design decisions you made using the perceptual and design principles. (300 words min)  

* moodboard, sketches