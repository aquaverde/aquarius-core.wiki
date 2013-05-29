# GoogleMaps

[config][2] | [javascript][3] | [Backend use][4] | [Frontend use][5] | [css use][6] | [bugs][7] 

 

## Config

*   there is a new file in config.d folder named 'maps.conf.php'. you will have to edit this file with the specified map-key for used domain-name. 

create the key here: [generate map-key][8] 

*   you can also config the color/width of polylines in this file 

 

## javascript

if you want to edit the color/width of a polyline shown on a maps-node you\`ll have to go to the file: public_html->admin->js->addmarker.js. there you\`ll have to edit colour and width variable. 

 

## Backend use

*   CATEGORIES NODE: 

1.  title 

*   CATEGORY NODE: 

1.  title 
2.  symbol (pictures/gmap_icons) 

*   MAPS NODE: 

1.  gmap_title 
2.  gmap 
3.  gmap\_cat (node\_id from Categories) 
4.  gmap_desc 
5.  gmap_pic (pictures/gmap) 
6.  gmap_link 

*   POLYLINE 

 

## Front-end use

    * {maps} -> for node-point -> '''<div id="map"></div>'''
    * {map category="mycat"} -> shows category 'mycat'
    * {map category="all"} -> shows all points/lines
    * {map overcat="myovercat"} -> shows overcat 'myovercar'
    * {map category="all" preview="mypreview"} -> shows 'mypreview' category,
    but loads all points/lines -> needed for mapmenu!!
    * {map category="all" preview_overcat="mypreview"} -> shows 'mypreview' 
    overcategory,but loads all points/lines -> needed for mapmenu!!
    
    * {mapmenu} -> creates a mapmenu
    

 

## css use

*   <div id="map" style="height:500px;width:500px;"></div> 
*   map_menu 

1.  map\_menu\_entry 

 

## bugs

*   PROBLEMS WHEN YOU MARK A POINT AS A POLYLINE ONE, BUT IT ISN`T 
*   PAINT A LINE WHICH IS IN A 'NONE LINE' KATEGORIE, DOESN`T MAKE SENSE 
