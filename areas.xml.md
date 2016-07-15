File: areas.xml

XML File

	1:	<?xml version="1.0"?>
	2:	
	3:	<areas version="2.0">
	4:	  <area id="xs:integer">
	5:	    <location id="xs:integer"/>
	6:	    ⁞
	7:	  </area>
	8:	</areas>



 1.1.2.	Description

The areas.xml file contains a list of all areas and in each area a list of all its locations. Only the IDs are stored. All distances information are provided by the matrices.xml file using the locations IDs.

 1.1.3.	Details
<table>
  <tr>
    <th>Line</th>
    <th>Field</th>
    <th>Attribute</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>4</td>
    <td>area</td>
    <td>id</td>
    <td>Id number of a given area.</td>
  </tr>
<tr>
    <td>5</td>
    <td>location</td>
    <td>id</td>
    <td>Id number of a given location.</td>
  </tr>
</table>