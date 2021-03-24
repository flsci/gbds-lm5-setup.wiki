<!--Guide-2-DSG-Guide/GIS-Layers-->

#### [ GBDS Landmark Update 2021 ] [ Guide-2 ]

<br>

# GIS Data


* [Layer Properties](#layer-props)
* [GIS Data Sources](#data-sources)
  * [Database Connections](#databases)
  * [File System](#file-systems)
  * [GIS Servers](#servers)

<br>

<a name="layer-props"></a>
## Layer Properties

> #### Edit Layer Symbology + Labels:
> * Go to the Inventory pane
> * `Right-click` the layer name
> * Select `Layer Properties` 


<table>
<tr>
  <td><img src="https://github.com/flsci/gbds-lm5-setup/blob/master/img/guide2/gis-data/layer-props-1.png" /></td>
  <td><img src="https://github.com/flsci/gbds-lm5-setup/blob/master/img/guide2/gis-data/layer-props-2.png" /></td>
</tr>
  <td><b>Figure 1:&#x00A0; (a)&#x00A0; Finding the Layer Properties window</b></td>
  <td><b>(b)&#x00A0; Layer Properties window</b></td>
</table>

<br>

<!--
### GIS Data Sources

> ### 1.&#x00A0; GIS File System

(wip)

<br>
-->

<a name="data-sources"></a>
## GIS Data Sources

##### [ [Database Connections](#databases) &#x00A0;&#x2022;&#x00A0; [File System](#file-systems) &#x00A0;&#x2022;&#x00A0; [GIS Servers](#servers) ]

<br>

<a name="databases"></a>
### Database Connections

> This feature has not been set up yet, but is in-progress.

<br>

<a name="file-systems"></a>
### File Systems

> This is currently where you can find shapefiles and images from the `lm4` database.

<br>

<a name="servers"></a>
### GIS Servers

> * **DSG now supports web-based GIS servers, including Web Map Services (WMS) and ArcGIS servers like the ArcGIS Living Atlas.**
> * **Connect to GIS web servers to access high-quality datasets, layers, and basemaps from a remote host,<br >&#x2192; like Esri's Living Atlas World Imagery basemap & Light Grey basemap :**

<table>
<tr>
  <td><img src="https://github.com/flsci/gbds-lm5-setup/blob/master/img/guide2/gis-data/living-atlas-imagery.png" /></td>
  <td><img src="https://github.com/flsci/gbds-lm5-setup/blob/master/img/guide2/gis-data/living-atlas-grey.png" /></td>
</tr>
<tr>
  <td><b>World Imagery basemap</b></td>
  <td><b>Light Grey basemap</b></td>
</tr>
</table>

<br>

#### – Getting Connected –

#### 1.&#x00A0; Start DSG &#x00A0; > &#x00A0; Open a new or existing session  

#### 2.&#x00A0; From `Inventory` or the `Quick Access toolbar` : click ![add-data-icon][add-data-icon] to add session data

[add-data-icon]: https://github.com/flsci/gbds-lm5-setup/blob/master/img/ow/plus-16.png

#### 3.&#x00A0; Click the `Add Data Sources...` button in the lower left corner of the `Add Data` window

> &#x2003;&#x21B3; opens <code>Preferences</code> window

#### 4.&#x00A0; Select `GIS Servers` in left panel &#x00A0; > &#x00A0; `Add Services`

<img src="https://github.com/flsci/gbds-lm5-setup/blob/master/img/guide2/gis-data/add-data-sources-3.png" />

#### 5.&#x00A0; Select tab in `Web URL Services` popup &#x00A0; > &#x00A0; `New`:
 
<table width="100%">
<tr>
  <td><img src="https://github.com/flsci/gbds-lm5-setup/blob/master/img/guide2/gis-data/add-data-sources-4.png" /></td>
  <td>
    <blockquote>
    <h4><code>New</code><br ><sup>&#x2003; &#x21B3; opens <code>Create Web URL Service</code> popup</sup>
    <br>&#x00A0;5.1&#x00A0; enter <code>Name</code> and <code>URL</code> &#x00A0; > &#x00A0; press <code>OK</code>
    <br>&#x00A0;5.2&#x00A0; select the new link in the <code>map services content</code> pane
    <br>&#x00A0;5.3&#x00A0; <code>Add to Preference</code> &#x00A0; > &#x00A0; <code>Close</code></h4>
    </blockquote>
  </td>
</tr>
</table>

<br>

#### 6.&#x00A0; Select `OK` in `Preferences` window

> &#x2003;&#x21B3; the new connection now appears in the `Available Data` pane of the `Add Data` window 

<br>

#### Sstarter list of servers<br ><sub>&#x21B3;Right-click links to open or copy</sub>

<table>
<tr>
  <td>Living Atlas: World Light Grey basemap</td>
  <td><a href="https://ut-austin.maps.arcgis.com/home/item.html?id=ed712cb1db3e4bae9e85329040fb9a49">About page</a></td>
  <td><a href="https://services.arcgisonline.com/ArcGIS/rest/services/Canvas/World_Light_Gray_Base/MapServer">Server URL</a></td>
</tr>
<tr>
  <td>Living Atlas: World Imagery basemap</td>
  <td><a href="https://ut-austin.maps.arcgis.com/home/item.html?id=10df2279f9684e4a9f6a7f08febac2a9">About page</a></td>
  <td><a href="https://services.arcgisonline.com/ArcGIS/rest/services/World_Imagery/MapServer">Server URL</a></td>
</tr>
<tr>
  <td>Living Atlas: World Topographic basemap</td>
  <td><a href="https://ut-austin.maps.arcgis.com/home/item.html?id=7dc6cea0b1764a1f9af2e679f642f0f5">About page</a></td>
  <td><a href="https://basemaps.arcgis.com/arcgis/rest/services/World_Basemap_v2/VectorTileServer">Server URL</a></td>
</tr>
<tr>
  <td>USGS NAMSS web map service</td>
  <td><a href="https://walrus.wr.usgs.gov/namss/web-services/">About page</a></td>
  <td><a href="https://walrus.wr.usgs.gov/namss/wms?request=GetCapabilities&service=WMS&version=1.1.1">Server URL</a></td>
</tr>
</table>

<br>

<hr>

[ Return to :&#x00A0; [DSG Guide][dsg-guide] &#x00A0;&#x2022;&#x00A0; [Home][home] ]

### &#x21B3; Next : tbd

[dsg-guide]: https://github.com/flsci/gbds-lm5-setup/wiki/DSG-Guide
[home]: https://github.com/flsci/gbds-lm5-setup/wiki

<br>
