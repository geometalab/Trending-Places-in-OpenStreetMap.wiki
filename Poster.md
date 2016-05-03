Title: **Trending Places in OpenStreetMap**

Title candidates(s):

1. Trending places on OpenStreetMap
1. Twitter bot tweeting about the trending OSM places

Subtitle: _A log analysis project with a Twitter bot_ 

Images (2 Images/pictures/screenshots ca. 1000px x 600px or better):
* Image text 1: Showing the hikes in number of views on main web map of OpenStreetMap at April, 10th 2016 (map visualization by CartoDB).
* Image text 2: Twitter bot status update with top 10 place names orderd by T-score, and a 2D chart.

Text: 

The goal of ‘Trending Places on Open Street Map’ is to find significant high activity on the main web map (‘slippy map’) of OpenStreetMap (OSM) by examining the views for a particular place. This activity may be indicative of a popular news or an event in that region. The slippy map consists of map tiles at different zoom levels. The total views for each of these tiles are logged each day and published with a delay of two days.  

This log is then taken as input by our system. First, all views from highest zoom level are aggregated up to zoom level 14. This sum is then compared to the same aggregations from six previous days. A hike in views is detected by the so called T-score, the standard deviation above mean. This prevents popular places to emerge as ‘trending’.  

A twitter bot tweets once a day about the top 10 trending places worldwide with a 2D chart showing absolute number of views of the same 10 places. Before this, the tile coordinates are reverse geocoded in order to get geographic names.  

Get daily updates and follow the Twitter bot @trending_places!

Geometa Lab at Institute for Software 

www.hsr.ch/geometalab 

Contributors: Matt Amos, Lukas Martinelli, Pavel Tyslacki and Joost Schouppe