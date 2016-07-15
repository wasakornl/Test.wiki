File: humanresource.xml

XML File

	1:	<?xml version="1.0"?>
	2:	
	3:	<humanResources version="2.0">
	4:	  <humanResource id="xs:integer">
	5:	    <startLocation id="xs:integer"/>
	6:	    <endLocation id="xs:integer"/>
	7:	    <contracts>
	8:	      <contract id="xs:integer"/>
	9:	      ⁞
	10:	    </contracts>
	11:	    <skills>
	12:	      <skill id="xs:integer" proficiencyLevel="xs:float" alternative="yes|no" />
	13:	      ⁞
	14:	    </skills>
	15:	    <availabilities>
	16:	      <availableAlltheTime/>
	17:	      <notAvailable/>
	17a	      <available day="xs:integer" from="xs:integer" to="xs:integer"
	18:	                 preferenceLevel="xs:float"/>
	19:	      ⁞
	20:	    </availabilities>
	21:	    <availableAreas>
	22:	      <availableInEveryArea/>
	23:	      <notAvailable/>
	23a	      <area id="xs:integer" preferenceLevel="xs:float"/>
	24:	      ⁞
	25:	    </availableAreas>
	26:	    <availableTransports>
	27:	      <transportationMode id="xs:integer" preferenceLevel="xs:float"/>
	28:	    </availableTransports>
	29:	    <preferredPartners>
	30:	      <hr id="xs:integer" preferenceLevel="xs:float"/>
	31:	      ⁞
	32:	    </preferredPartners>
	33:	  </humanResource>
	34:	  ⁞
	35:	</humanResources>
	36:	

 1.3.2.	Description
	The humanresources.xml file presents all the information and preferences of staff members. The file is composed by a list of staff members each one with its basic data and preferences.

 1.3.3. Details
<table>
<tr>
    <th>Line</th>
    <th>Field</th>
    <th>Attribute</th>
    <th>Description</th>
  </tr>
<tr><td>4:</td> <td>humanResource</td> <td>id</td> <td>Id of a given human resource.</td> </tr>
<tr><td>5:</td> <td>startLocation</td> <td>id</td> <td>Id of the start location in which the staff member starts its daily route.</td> </tr>
<tr><td>6:</td> <td>endLocation</td> <td>id</td> <td>Id of the end location in which the staff member starts its daily route.</td> </tr>
<tr><td>7:</td> <td>contracts</td> <td>-</td> <td>List of contracts valid for the given staff member.</td> </tr>
<tr><td>8:</td> <td>contract</td> <td>id</td> <td>Id of a valid contract.</td> </tr>
<tr><td>11:</td> <td>skills</td> <td>-</td> <td>List of skills possessed by a staff member.</td> </tr>
<tr><td>12:</td> <td>skill</td> <td>id</td> <td>Id of a skill. Note that the id is the only information stored in the files.</td> </tr>
<tr><td>12:</td> <td>skill</td> <td>proficiencyLevel</td> <td>Proficiency level of the staff member in the given skill.</td> Default value: 0.0.</td></tr>
<tr><td>12:</td> <td>skill</td> <td>alternative</td> <td>Indicates if the given skill is a main skill (no) or an alternative skill (yes). Alternative skills are used in case no one else has the skill to perform a given task. Default value: no.</td></tr>
<tr><td>16:</td> <td>availabilities</td> <td>-</td> <td>List of time periods in which the given staff member is available to work.</td> </tr>
<tr><td>17:</td> <td>availableAllTheTime</td> <td>-</td> <td>Empty field indicating that a staff member is available all the time during the timetabling period.</td> </tr>
<tr><td>17a</td> <td>notAvailable</td> <td>-</td> <td>Empty field indicating that a staff member is not available during the timetabling period.</td> </tr>
<tr><td>17:</td> <td>available</td> <td>day</td> <td>Field containing the availability information. The attribute day contain the number of a timetabling day.</td></tr>
<tr><td>18:</td> <td>available</td> <td>from/to</td> <td>Attributes from and to represents the time interval in which the given staff member is available on the day 'day'.</td> </tr>
<tr><td>19:</td> <td>available</td> <td>preferenceLevel</td> <td>Indicates the preference level for the availability. Default value: 0.0.</td> </tr>
<tr><td>22:</td> <td>availableAreas</td> <td>-</td> <td>List of areas in which the given staff member is available to work.</td> </tr>
<tr><td>23:</td> <td>availableInEveryArea</td> <td>-</td> <td>Means that the given transportation mode is available in all areas.</td></tr> 
<tr><td>24:</td> <td>area</td> <td>id</td> <td>Id of the area in which the staff member is available.</td> </tr>
<tr><td>24:</td> <td>area</td> <td>preferenceLevel</td> <td>Indicates the preference level for the area. Default value: 0.0.</td> </tr>
<tr><td>27:</td> <td>availableTransports</td> <td>-</td> <td>List of transportation modes that can be considered for a given staff member.</td> </tr>
<tr><td>28:</td> <td>transportationMode</td> <td>id</td> <td>Id of a valid transportation mode, compliant with the transportationmodes.xml file.</td> </tr>
<tr><td>28:</td> <td>transportationMode</td> <td>preferencelevel</td> <td>Indicates the preference level for the transportation mode. Default value: 0.0.</td> </tr>
<tr><td>30:</td> <td>preferredPartners</td> <td>-</td> <td>List of the partners that are preferred (or unpreferred) to work together with the given staff member.</td> </tr>
<tr><td>31:</td> <td>hr</td> <td>id</td> <td>Id of a valid staff member.</td> </tr>
<tr><td>31:</td> <td>hr</td> <td>preferenceLevel</td> <td>Indicates the preference level for the given partner.</td> </tr>
</table>
