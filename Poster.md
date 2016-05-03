Title: **Trending Places in OpenStreetMap**

Title candidates(s):

1. Trending places on OpenStreetMap
1. Twitter bot tweeting about the trending OSM places

Subtitle: _A log analysis project with a Twitter bot_ 

Images (2 Images/pictures/screenshots ca. 1000px x 600px or better):
* Image text 1: Trending places showing the hikes in number of views on main web map of OpenStreetMap at April, 10th 2016 (Map by CartoDB).
* Image text 2: Twitter bot status update with a listing of top 10 place names (orderd by T-score) and a 2D chart (re-ordered by absolute number of views) .

Text: 

The goal of ‘Trending Places on Open Street Map’ is to find unusual activity on the main web map site (‘slippy map’) of OpenStreetMap (OSM) by examining the views for a particular place. This activity may be indicative of a popular news or event in that region. The slippy map consists of tiles of a map at different zoom levels. The total views for each of these tiles are logged, anonymized and published with a delay of two days.  

The algorithm takes this log as input and sums up all the views for a tile at zoom levels 14 to 19. This is then compared to the view aggregations over six previous days. A hike in views is detected by a simple statistical value called z-score (standard deviation above mean) which prevents popular places to emerge as ‘trending’.  

A twitter bot tweets once a day about the top 10 trending places worldwide with a chart. Before this, the tile coordinates are reverse geocoded in order to get geographic names.  

Get daily updates and follow the Twitter bot @trending_places!


Geometa Lab at Institute for Software 

www.hsr.ch/geometalab 

Contributors: Matt Amos, Lukas Martinelli, Pavel Tyslacki and Joost Schouppe