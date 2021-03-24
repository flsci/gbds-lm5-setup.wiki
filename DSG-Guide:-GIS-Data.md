<!--Guide-2-DSG-Guide/GIS-Layers-->

### Contents

* [Layer Properties](#layer-props)
* [GIS Data Sources](#data-sources)
  * [Database Connections](#databases)
  * [File System](#file-systems)
  * [GIS Servers](#servers)


<!-- ---------------------------------------------------------------------- -->
<hr>

<a name="layer-props"></a>
# Layer Properties

<br>

> #### Finding the `Layer Properties` window :

<table style="width:100%">
<tr>
    <td align="left" width="300px">
    <ol><li>Go to the Inventory pane</li>
        <li>Right-click the layer name</li>
        <li>Select <code><b>Layer Properties</b></code></li>
    </ol>
    </td>
    <td><img src="https://github.com/flsci/gbds-lm5-setup/blob/master/img/guide2/gis-data/layer-props-1.png"/>
    </td>
</tr>
</table>

<br>

> #### Layer Properties window :

<img src="https://github.com/flsci/gbds-lm5-setup/blob/master/img/guide2/gis-data/layer-props-2.png" width="40%"/>

<!-- ---------------------------------------------------------------------- -->
<br><hr>

<a name="data-sources"></a>
# GIS Data Sources

##### [ [Database Connections](#databases) &#x00A0;&#x2022;&#x00A0; [File System](#file-systems) &#x00A0;&#x2022;&#x00A0; [GIS Servers](#servers) ]

<!-- ---------------------------------------------------------------------- -->
<br>

<a name="databases"></a>
> ## Database Connections
>
> This feature has not been set up yet, but is in-progress.

<!-- ---------------------------------------------------------------------- -->
<br>

<a name="file-systems"></a>
> ## File Systems
>
> This is currently where you can find shapefiles and images from the `lm4` database.

<!-- ---------------------------------------------------------------------- -->
<br>

<a name="servers"></a>
> ## GIS Servers
>
> DSG now supports web-based GIS servers, like Esri's ArcGIS Living Atlas of the World.

<br>

> #### ArcGIS Living Atlas basemaps : World Imagery & Light Grey reference

<table>
<tr>
  <td><img src="https://github.com/flsci/gbds-lm5-setup/blob/master/img/guide2/gis-data/living-atlas-imagery.png" /></td>
  <td><img src="https://github.com/flsci/gbds-lm5-setup/blob/master/img/guide2/gis-data/living-atlas-grey.png" /></td>
</tr>
</table>

<!-- ---------------------------------------------------------------------- -->
<br>

### Starter list of servers<br ><sub>&#x21B3;Right-click links to open or copy</sub>

<table>
<tr>
  <td>
    <b>ESRI ArcGIS Living Atlas of the World</b>
    <br><a href="https://livingatlas.arcgis.com/en/home/">home</a> &#x00A0;&#x2022;&#x00A0; <a href="https://livingatlas.arcgis.com/en/browse/#d=2">browse</a>
    <br>&#x00A0;
  </td>
  <td>
    &#x2022;&#x00A0; <a href="https://ut-austin.maps.arcgis.com/home/item.html?id=ed712cb1db3e4bae9e85329040fb9a49">World Light Grey reference</a>
    <br>&#x2022;&#x00A0; <a href="https://ut-austin.maps.arcgis.com/home/item.html?id=10df2279f9684e4a9f6a7f08febac2a9">World Imagery basemap</a>
    <br>&#x2022;&#x00A0; <a href="https://ut-austin.maps.arcgis.com/home/item.html?id=7dc6cea0b1764a1f9af2e679f642f0f5">World Topographic basemap</a>
  </td>
  <td>
    <a href="https://services.arcgisonline.com/ArcGIS/rest/services/Canvas/World_Light_Gray_Base/MapServer">[ Server URL ]</a>
    <br><a href="https://services.arcgisonline.com/ArcGIS/rest/services/World_Imagery/MapServer">[ Server URL ]</a>
    <br><a href="https://basemaps.arcgis.com/arcgis/rest/services/World_Basemap_v2/VectorTileServer">[ Server URL ]</a>
  </td>
</tr>
<tr>
  <td>
    <b>National Archive of Marine Seismic Surveys &#x2003;&#x2003;</b>
    <br><a href="https://walrus.wr.usgs.gov/namss/">home</a> &#x00A0;&#x2022;&#x00A0; <a href="https://walrus.wr.usgs.gov/namss/search/">browse</a>
    <br>&#x00A0;
  </td>
  <td>
    &#x2022;&#x00A0; <a href="https://walrus.wr.usgs.gov/namss/web-services/">NAMSS web map service</a>
    <br>&#x00A0;
    <br>&#x00A0;
  </td>
  <td>
    <a href="https://walrus.wr.usgs.gov/namss/wms?request=GetCapabilities&service=WMS&version=1.1.1">[ Server URL ]</a>
    <br>&#x00A0;
    <br>&#x00A0;
  </td>
</tr>
</table>

<!-- ---------------------------------------------------------------------- -->
<br>

> ### Getting Connected

#### 1.&#x00A0; Start DSG &#x00A0; > &#x00A0; Open a new or existing session  

#### 2.&#x00A0; From `Inventory` or the `Quick Access toolbar` : &#x00A0; click &#x00A0; ![add-data-icon][add-data-icon] &#x00A0; to add session data

[add-data-icon]: https://github.com/flsci/gbds-lm5-setup/blob/master/img/ow/plus-16.png

#### 3.&#x00A0; Click the `Add Data Sources...` button in the lower left corner of the `Add Data` window

&#x2002;&#x2003;&#x2192; opens `Preferences` window<br>

#### 4.&#x00A0; Select `GIS Servers` in left panel &#x00A0; > &#x00A0; `Add Services`

<img src="https://github.com/flsci/gbds-lm5-setup/blob/master/img/guide2/gis-data/add-data-sources-3.png" width="50%"/>

<br>

#### 5.&#x00A0; Select tab in `Web URL Services` popup &#x00A0; > &#x00A0; `New`

&#x2003; &#x21B3; opens `Create Web URL Service` popup

<table style="width:100%">
<tr>
    <td align="left" width="500px">
    <ol type="a">
        <li>enter <code><b>Name</b></code> and <code><b>URL</b></code> &#x00A0; > &#x00A0; <code><b>OK</b></code></li>
        <li>select the new link in the <code><b>Map Services Content</b></code> pane</li>
        <li><code><b>Add to Preference</b></code> &#x00A0; > &#x00A0; <code><b>Close</b></code></li>
    </ol>    
    </td>
    <td><img src="https://github.com/flsci/gbds-lm5-setup/blob/master/img/guide2/gis-data/add-data-sources-4.png"/>
    </td>
</tr>
</table>

<!-- ---------------------------------------------------------------------- -->
<br>

#### 6.&#x00A0; Select `OK` in `Preferences` window

&#x2003; &#x2192; the new connection now appears in the `Available Data` pane of the `Add Data` window 

<!-- ---------------------------------------------------------------------- -->
<br><hr>

[DSG Guide][dsg-guide] &#x00A0;&#x2022;&#x00A0; [Home][home]

[dsg-guide]: https://github.com/flsci/gbds-lm5-setup/wiki/DSG-Guide
[home]: https://github.com/flsci/gbds-lm5-setup/wiki

<br>
