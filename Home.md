# Introduction

Geospatial data is important in many civic tech projects.  The data, published by various stakeholders, are used in multiple hackforla projects.  A few recent examples include:

  * [311-data](https://github.com/hackforla/311-data) - Foundation project combining live 311 data (**point** features) and Neighborhood Council (**polygon** features) into a portal for empowerla
  * [accessthedata](https://github.com/hackforla/access-the-data) - Combines 311 requests (**point** features) and Neighborhood Council boundaries (**polygon** features) to create data stories for workshops
  * [Pedestrian Safety Analysis](https://github.com/hackforla/data-science/tree/main/Pedestrian_Data) - Maps traffic accidents (**point** features), administrative boundaries (**polygon** features), and intersection data (**point** features) to analyze accident patterns

The typical geodata workflow includes the steps to `find and combine` multiple feature layers into a unified picture of the world.  Once the data is assembled, statistical and visualization tools are used to tell the story.  Analysis may be centered on one variable, but understanding comes from the other contextual features. <br><br>
This note is intended to get you started with basic geospatial analysis.  Specifically:

  1) Geodata overview and where to look for data
  2) Using the python data ecosystem to process and analyze
  3) Basic map visualizations in geospatial analysis
  4) Ideas on putting it all together


# Understanding Geospatial Data

Governments at the national, state, county, and local levels produce open data.  Each dataset is purpose-built, by a department for a given use. Geospatial analysts need to understand the why of the data and its implications for data fusion.  <p>

In Los Angeles, there are some important sites for data.

<ol>
  <li> The City of Los Angeles has two data portals, <a href="https://data.lacity.org">LA Data</a> and <a href="https://geohub.lacity.org">LA geodata</a>.  Explore the data at each of these sites to see what they offer!
  <li> The County of LA also <a href="https://data.lacounty.gov/">publishes data</a>.  You always need to understand which jurisdiction is responsible for the data.  A good example is the property tax assessor - that is usually a county function.
  <li> The Southern California Association of Governments (SCAG) also publishes <a href="https://gisdata-scag.opendata.arcgis.com/">open data</a> on the LA region.
  <li> Finally, while there are many other data sources, a couple are important.  First is <a href="https://www.census.gov/data.html">US Census data</a>.  It is the authoritative source for demographics, but it can be a bit complicated to navigate.  Second is <a href="https://www.openstreetmap.org/#map=5/38.007/-95.844">OpenStreetMap</a>.  OSM has good road network data, points of interest, and an open source geocoder!
</ol><br>

<HTML>

<body>
<table border:"0px" cellpadding="10" width="1200">
<tr>

<td border="0px" width="600">

Geospatial data formats include both vector and raster.  For this brief I focus on three vector data types. <p>
<ul>
  <li><strong>Points</strong></li> This format is used for features like buildings, 311 requests, traffic accidents.  The location information typically comes as latitude, longitude pairs, geometries (encoded latitude, longitude), or addresses.  For spatial analysis need the geometry so some processing may be required.
  <li><strong>Lines</strong></li> This format is used for linear features like roads, rivers, or power distribution lines.  Depending on the application, this data is represented as geometries and/or network objects. 
  <li><strong>Polygons</strong></li> Features in this category include boundary features like Neighborhood Councils, City Council Districts, cities, and census tracts.  These datasets will include geometries.
</ul>
</td>
<td border="0px" width="600">
<img src="https://cityofdelta.net/sites/default/files/styles/gallery500/public/imageattachments/planning/page/2321/what_is_gis_0.jpg" width="600" height="400" align="center"/>
</td>
</tr>

</table>
</body>
</html>

It is often said that [spatial is special](https://www.e-education.psu.edu/maps/l2_p2.html).  Geodata enables the `where` in our models. It adds to non-spatial data science, providing notions of location, distance, and spatial interactions/relationships.  To use spatial data we need to deal with some representational issues. I'll address a few issues to wrap up this section.

  1. Coordinate reference systems - 

  2. Scale

  3. Standards

# Geospatial Tools, Analysis, and Visualization

This note assumes you know the basics of python and jupyter for [data analysis](https://github.com/hackforla/data-science/wiki/Intro-to-Data-Analysis-With-Python).  It is focused on basic geodata tools.  There are many options not covered.  For example, it does not address GIS tools, like QGIS or ArcGIS.  I've also limited the explanation of map visualization tools.  There are [many options](https://holoviz.org/tutorial/Overview.html).

## Python libraries

## Visualization

## Putting it all together

### Next steps - GDS

# Resources

# References
