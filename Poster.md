Title: **Trending Places in OpenStreetMap**

Title candidates(s):

1. Trending places on OpenStreetMap
1. Twitter bot tweeting about the trending OSM places

Subtitle: _A big data project with a Twitter bot_ 

Images (2 Images/pictures/screenshots ca. 1000px x 600px or better):
* Image text 1: Showing trending places on main web map of OpenStreetMap at April, 10th 2016 (map by CartoDB).
* Image text 2: Twitter bot status update with top 10 place names ordered by T-score and with a 2D chart attached showing absolute no. of views of previous 7 days.

Text: 

The goal of ‘Trending Places on Open Street Map’ is to find significant high activity on the main web map (‘slippy map’) of OpenStreetMap (OSM) by examining the views for a particular place. This activity may be indicative of popular news or events in that region. The slippy map consists of map tiles at different zoom levels. The total views for each of these tiles are logged daily and published with a delay of two days.  

This log is then taken as input by our system. First, all views from zoom level 19 are aggregated up to zoom level 14. This value is then compared to the same aggregations from six previous days. A hike in views is detected by the so called T-score, the standard deviation above mean. This prevents popular places to emerge as ‘trending’.  

A twitter bot tweets once a day about the top 10 trending places worldwide with a 2D chart showing the absolute number of views of the same places. Before this, the tile coordinates are reverse geocoded in order to get geographic names.  

Get daily updates and follow the Twitter bot @trending_places!

Geometa Lab at Institute for Software 

www.hsr.ch/geometalab 

Contributors: Matt Amos, Lukas Martinelli, Pavel Tyslacki and Joost Schouppe