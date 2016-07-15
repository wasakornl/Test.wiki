File: transportationmodes.xml

XML File

	1:	<?xml version="1.0"?>
	2:	
	3:	<transportationModes version="2.0">
	4:	  <transportationMode id="xs:integer">
	5:	    <distanceMatrix id="xs:integer"/>
	6:	    <timeMatrix id="xs:integer"/>
	7:	    <availableAreas>
	8:	      <availableInEveryArea/>
	9:	      <area id="xs:integer"/>
	10:	      ⁞
	11:	    </availableAreas>
	12:	    <costs>
	13:	      <costMatrix id="xs:integer"/>
	14:	      <fixedMileage mileRate="xs:float" minimumPayment="xs:float"/>
	15:	      <tasksMileages>
	16:	        <standardMileage mileRate="xs:float" minimumPayment="xs:float"/>
	17:	        <mileage taskId="xs:integer" mileRate="xs:float" minimumPayment="xs:float"/>
	18:	        ⁞
	19:	      </tasksMileages>
	20:	    </costs>
	21:	  </transportationMode>
	22:	</transportationModes>

 1.2.2.	Description

The transportationmodes.xml file presents all the information regarding the available transportation modes. Note that if different staff members use similar transportation modes (for instance, car), but the cost is calculated differently, two different transportation modes should be used, one for each staff member.

 1.2.3.	Details
<table>
<tr>
    <th>Line</th>
    <th>Field</th>
    <th>Attribute</th>
    <th>Description</th>
  </tr>
<tr><td>4 </td><td>transportationMode </td><td>id </td><td>Id of a given transportation mode (car, bus, etc.). </td></tr>
<tr><td>5 </td><td>distanceMatrix </td><td>id </td><td>Id of the distance matrix used by this transportation mode. </td></tr>
<tr><td>6 </td><td>timeMatrix </td><td>id </td><td>Id of the time matrix used by this transportation mode. </td></tr>
<tr><td>7 </td><td>availableAreas </td><td>- </td><td>Area in which the transportation mode is available. </td></tr>
<tr><td>8 </td><td>availableInEveryArea </td><td>- </td><td>Means that the given transportation mode is available in all areas. </td></tr>
<tr><td>9 </td><td>area </td><td>id </td><td>Id of the area in which the given transportation mode is available. </td></tr>
<tr><td>12 </td><td>costs </td><td>- </td><td>Field indicating how the costs are calculated for the given transportation mode. Note that if multiple costs are selected, they should be summed. </td></tr>
<tr><td>13 </td><td>costMatrix </td><td>id </td><td>Id of the matrix containing the travelling costs between locations. </td></tr>
<tr><td>14 </td><td>fixedMileage </td><td>- </td><td>This field indicated a fixed mileage for all routes.</td></tr>
<tr><td>14 </td><td>fixedMileage </td><td>mileRate </td><td>This attribute is a real value representing the locomotion costs of the given transportation mode for a mile. </td></tr>
<tr><td>14 </td><td>fixedMileage </td><td>minimumPayment </td><td>This attribute is a real value representing the minimum amount that should be paid for a travel. Default value 0.0.</td></tr>
<tr><td>15 </td><td>tasksMileages </td><td>- </td><td>This field represents a cost mode where travelling to each task has different costs.</td></tr>
<tr><td>16 </td><td>standardMileage </td><td>- </td><td>This field represents a standard value to be used in case a task has no special mileage.</td></tr>
<tr><td>16 </td><td>standardMileage </td><td>mileRate </td><td>This attribute is a real value representing the locomotion costs of the given transportation mode for a mile.</td></tr>
<tr><td>16 </td><td>standardMileage </td><td>minimumPayment </td><td>This attribute is a real value representing the minimum amount that should be paid for a travel. Default value 0.0. </td></tr>
<tr><td>17 </td><td>mileage </td><td>- </td><td>This field contains the value to calculate the mileage to a specific task. </td></tr>
<tr><td>17 </td><td>mileage </td><td>taskId </td><td>The id of the task for the given mileage costs.</td></tr>
<tr><td>17 </td><td>mileage </td><td>mileRate </td><td>This attribute is a real value representing the locomotion costs of the given transportation mode for a mile. </td></tr>
<tr><td>17 </td><td>mileage </td><td>minimumPayment </td><td>This attribute is a real value representing the minimum amount that should be paid for a travel. Default value 0.0. </td></tr>
</table>

