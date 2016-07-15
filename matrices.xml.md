File: matrices.xml

XML File

	1:	<?xml version="1.0"?>
	2:	
	3:	<matrices version="2.0">
	4:	  <matrix id="xs:integer"type="distance|time|cost">
	5:	    <nOfLocations>xs:integer</nOfLocations>
	6:	    <nOfTimeIntervals>xs:integer</nOfTimeIntervals>
	7:	    <locationList>
	8:	      <location id="xs:integer"/>
	9:	      ⁞
	10:	    </locationList>
	11:	    <timeIntervalList>
	12:	      <time id="xs:integer" from="xs:integer" to="xs:integer"/>
	13:	      ⁞
	14:	    </timeIntervalList>
	15:	    <data>
	16:	      <interval id="xs:integer">0.0,...,0.0</interval>
	17:	      ⁞
	18:	    </data>
	19:	  </matrix>
	20:	  ⁞
	21:	</matrices>

 1.6.2.	Description

The matrices.xml file presents all distance and time matrices for a given instance.

 1.6.3.	Details

<table>
<tr>
    <th>Line</th>
    <th>Field</th>
    <th>Attribute</th>
    <th>Description</th>
  </tr>
<tr><td>4:</td><td>matrix</td><td>id</td><td>The id of a matrix. </td></tr>
<tr><td>4:</td><td>matrix</td><td>type</td><td>A matrix can be a distance matrix, a time matrix or a cost matrix, this attribute indicates which one.</td></tr>
<tr><td>5:</td><td>nOfLocations</td><td>-</td><td>Number of locations covered by the matrix.</td></tr>
<tr><td>6:</td><td>nOfIntervals</td><td>-</td><td>Number of time intervals covered by the matrix.</td></tr>
<tr><td>7:</td><td>locationList</td><td>-</td><td>List of the locations. The order of the data presented follows the one of this list.</td></tr>
<tr><td>8:</td><td>location</td><td>id</td><td>Id of a location.</td></tr>
<tr><td>11:</td><td>timeIntervalList</td><td>-</td><td>List of time intervals. </td></tr>
<tr><td>12:</td><td>time</td><td>id</td><td>Id of a time interval.</td></tr>
<tr><td>12:</td><td>time</td><td>from/to</td><td>Time covered by the current time interval.</td></tr>
<tr><td>15:</td><td>data</td><td>-</td><td>The data of the matrix. </td></tr>
<tr><td>16:</td><td>interval</td><td>id</td><td>The id of the interval covered by the data.</td></tr>
<tr><td>16:</td><td>interval</td><td>-</td><td>The data of the matrix, presented as a list of real values separated by commas. </td></tr>
</table>