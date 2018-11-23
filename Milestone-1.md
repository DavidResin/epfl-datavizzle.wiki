## Project ID
40

## SCIPERs
* 225452
* 299719
* 300198

## Data viz url
https://davidresin.github.io/DataVizzle/

## Github link
https://github.com/DavidResin/DataVizzle

## Exploratory data analysis

### What viz have you used to gain insights on the data? What are your preprocessing steps, etc? (200 words)

We queried and exported the data as csv from  the Google BigQuery GDELT dataset, selecting events having the Red Cross as first Actor, and filtered for events with at least 100 mentions, which gave around 2800 events out of 250000 in total. This allowed us to download it as csv directly, the next step is to use the BigQuery JS API and query GDelt dynamically from our code. First we used jupyter notebooks and pandas with matplotlib to get some basic descriptive statistics. We plotted histograms of events over time, to get a sense of the time distribution of the NGO activities. Next we plotted the events with their locations on a world map, which also showed the infamous 'null island', meaning there were also some events with null values in the location present for the data. For these events we decided to exclude them from the map for now, as they make up a negligible fraction of the data.

## Design

### What are the different visualizations you considered? Did you deviate from your initial proposal? (it’s ok). Justify the design decisions you made using the perceptual and design principles. (300 words min)

Our initial project was to use the GDelt dataset to explore the evolution and decline of conspiracy theories across different periods. At the time, our understanding of what GDelt was comprised of was inaccurate and therefore after some playing around we realized that this project would not work as intended, as GDelt did not provide the means we needed to efficiently locate, classify, and work with conspiracy articles. We thought about different revisions of our idea, but we ultimately decided to move away from it entirely to start with another subject around GDelt that we found interest in: NGOs and their actions around the world. Indeed, GDelt contains a lot of information about NGOs and IGOs and we used that to our advantage.

The idea that has carried on ever since is to be able to observe the actions of NGOs and IGOs around the world through their coverage both in time and space, using a map along with a histogram. We aim at being able to filter which organizations and covering countries to see or not, with zooming and panning. Joined with the tone scores of articles provided in GDelt, we would be able to visualize how favorable and aware a country's media is towards certain issues, regions or organizations. We think it will be interesting to be able to filter by time-period, with start and end sliders.

The overall feel should be quite organic, making it clear about what click will do what. Buttons to select NGOs/IGOs will be obvious, we will provide a switch between 2 modes : select a country to see all its coverage of events, and select an event to see all its coverage by countries. Any selection of data will be reflected on a time histogram at the bottom. All of this is illustrated in the sketch we provided.

## Sketches and wireframes

### Upload your sketches, wireframes and the moodboard that drove your inspirations.

Docs are ready