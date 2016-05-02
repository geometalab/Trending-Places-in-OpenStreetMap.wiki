Title candidates(s):

1. Trending places on OpenStreetMap
1. Twitter bot tweeting about the trending OSM places

Title: Trending Places in OpenStreetMap

Subtitle: A log analysis project with a Twitter bot (10th April, 2016) 

Images:

* Two Images/pictures/screenshots ca. 1000px x 600px or better.
* Image text 1: Trending places showing the increase in the number of views on a web map (CartoDB).
* Image text 2: Twitter bot status update with a chart of absolute values of views and place names orderd by z-score.

Text: 

The goal of ‘Trending Places on Open Street Map’ is to find unusual activity on the main web map site (‘slippy map’) of OpenStreetMap (OSM) by examining the views for a particular place. This activity may be indicative of a popular news or event in that region. The slippy map consists of tiles of a map at different zoom levels. The total views for each of these tiles are logged, anonymized and published with two day's delay.  

The algorithm takes these views as input and sums all the views for a place at different zoom levels. This is then compared to the views of the place over 7 previous days. A hike in views is detected by the means of a z-score, a relative value, preventing popular places to emerge as ‘trending’.  

A twitter bot tweets once a day about the top 10 trending places worldwide with a chart. Before this, the tile coordinates are reverse geocoded in order to get geographic names.  

Get daily updates and follow our Twitter bot @trending_places!


Geometa Lab at Institute for Software 

www.hsr.ch/geometalab 

Contributors: Matt Amos, Lukas Martinelli, Pavel Tyslacki and Joost Schouppe.

---
