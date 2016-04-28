Title candidates(s):

1. Trending places on OpenStreetMap
1. Graphs of top 10 trending places on 10th April, 2016
1. Twitter bot tweeting about the trending OSM places

Title: Trending Places in OpenStreetMap

Subtitle: Log analysis 10th April, 2016 

Images:

* Two Images/pictures/screenshots ca. 1000px x 600px or better.
* Image text 1: Trending places showing the increase in the number of views in CartoDB.
* Image text 2: Twitter bot status update with graphical representation of place views.

Text: 

This is a project to find extraordinary activity on the main web map site (‘slippy map’) of OpenStreetMap (OSM). This activity can indicate a news or an event in a region. The slippy map consists of map tiles at different zoom levels. The delivery of these tiles are logged, anonymized and published with two day's delay. 

The algorithm takes this as input and aggregates all views within a zoom level range (e.g. 12 down to 19). This is compared to an interpolated value (z-score) of 7 days before. A hike is detected by the increase of the z-score which is a relative value which prevents popular places from emerging as ‘trending’.

A twitter bot tweets once a day about the top 10 trending places worldwide with a chart. Before, the tile coordinates are reverse geocoded in order to get geographic names.

Get daily updates and follow our Twitter bot @trending_places!

Geometa Lab at Institute for Software 

www.hsr.ch/geometalab 

Contributors: Matt Amos, Lukas Martinelli, Pavel Tyslacki and Joost Schouppe.

---
