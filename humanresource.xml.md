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

