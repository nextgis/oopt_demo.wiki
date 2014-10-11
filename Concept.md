**Where**

Demo to be shown on the 40' touch-screens at the exibition.

**Functionality**

1. A globe zoomed it to Russia
2. Zoom in, zoom out, rotate etc. (touch support built-in in Cesium)
2. Two basemaps - Bing (default) and OpenStreetMap. Two buttons in lower left corner to switch.
3. A datalayer with boundaries of protected areas (Zapovedniks and National Parks), each category shown in different color. Datasets can be found [here](http://gis-lab.info/qa/oopt.html#.D0.9F.D0.BE.D0.BB.D1.83.D1.87.D0.B5.D0.BD.D0.B8.D0.B5_.D0.B4.D0.B0.D0.BD.D0.BD.D1.8B.D1.85) (GeoJSON).
4. Clicking on the polygon: a) zooms-in (flies?) to an area and shows three big buttons near it: I (information), Camera (photos), Videocamera (video), Globe (webpage)
5. I - shows window with plain text
6. Camera - shows lightbox with listable photos (with descriptions)
7. Videocamera - shows lightbox with video (autostart)
8. Globe - opens up a browser with the official website.
9. Home button in a upper right corner - resets everything to default
10. App should reset to initial state after 1 min of inactivity

**Data structure**

<pre>
1041 (oopt-id)
|
+--photo
|  |
|  +--1.jpg
|  +--2.jpg
|
+--\video
|  |
|  +--1.mov
|  +--2.mov
</pre>

**Questions**

* How to store official link? Embed in GeoJSON?
* How to store short info? Separate text/html file in data structure?