XML File

    <?xml version="1.0"?>
      <transportationModes version="2.0">
      <transportationMode id="xs:integer">
        <distanceMatrix id="xs:integer"/>
        <timeMatrix id="xs:integer"/>
        <availableAreas>
          <availableInEveryArea/>
          <area id="xs:integer"/>
          ⁞
        </availableAreas>
        <costs>
          <costMatrix id="xs:integer"/>
          <fixedMileage mileRate="xs:float" minimumPayment="xs:float"/>
          <tasksMileages>
            <standardMileage mileRate="xs:float" minimumPayment="xs:float"/>
            <mileage taskId="xs:integer" mileRate="xs:float" minimumPayment="xs:float"/>
            ⁞
          </tasksMileages>
        </costs>
      </transportationMode>
    </transportationModes>

 1.2.2.	Description

The transportationmodes.xml file presents all the information regarding the available transportation modes. Note that if different staff members use similar transportation modes (for instance, car), but the cost is calculated differently, two different transportation modes should be used, one for each staff member.

 1.2.3.	Details
<table>
  <tr><th>4 </th><th>transportationMode </th><th>id </th><th>Id of a given transportation mode (car, bus, etc.). </th></tr>
<tr><th>5 </th><th>distanceMatrix </th><th>id </th><th>Id of the distance matrix used by this transportation mode. </th></tr>
<tr><th>6 </th><th>timeMatrix </th><th>id </th><th>Id of the time matrix used by this transportation mode. </th></tr>
<tr><th>7 </th><th>availableAreas </th><th>- </th><th>Area in which the transportation mode is available. </th></tr>
<tr><th>8 </th><th>availableInEveryArea </th><th>- </th><th>Means that the given transportation mode is available in all areas. </th></tr>
<tr><th>9 </th><th>area </th><th>id </th><th>Id of the area in which the given transportation mode is available. </th></tr>
<tr><th>12 </th><th>costs </th><th>- </th><th>Field indicating how the costs are calculated for the given transportation mode. Note that if multiple costs are selected, they should be summed. </th></tr>
<tr><th>13 </th><th>costMatrix </th><th>id </th><th>Id of the matrix containing the travelling costs between locations. </th></tr>
<tr><th>14 </th><th>fixedMileage </th><th>- </th><th>This field indicated a fixed mileage for all routes.</th></tr>
<tr><th>14 </th><th>fixedMileage </th><th>mileRate </th><th>This attribute is a real value representing the locomotion costs of the given transportation mode for a mile. </th></tr>
<tr><th>14 </th><th>fixedMileage </th><th>minimumPayment </th><th>This attribute is a real value representing the minimum amount that should be paid for a travel. Default value: 0.0.</th></tr>
<tr><th>15 </th><th>tasksMileages </th><th>- </th><th>This field represents a cost mode where travelling to each task has different costs.</th></tr>
<tr><th>16 </th><th>standardMileage </th><th>- </th><th>This field represents a standard value to be used in case a task has no special mileage.</th></tr>
<tr><th>16 </th><th>standardMileage </th><th>mileRate </th><th>This attribute is a real value representing the locomotion costs of the given transportation mode for a mile.</th></tr>
<tr><th>16 </th><th>standardMileage </th><th>minimumPayment </th><th>This attribute is a real value representing the minimum amount that should be paid for a travel. Default value: 0.0. </th></tr>
<tr><th>17 </th><th>mileage </th><th>- </th><th>This field contains the value to calculate the mileage to a specific task. </th></tr>
<tr><th>17 </th><th>mileage </th><th>taskId </th><th>The id of the task for the given mileage costs.</th></tr>
<tr><th>17 </th><th>mileage </th><th>mileRate </th><th>This attribute is a real value representing the locomotion costs of the given transportation mode for a mile. </th></tr>
<tr><th>17 </th><th>mileage </th><th>minimumPayment </th><th>This attribute is a real value representing the minimum amount that should be paid for a travel. Default value: 0.0. </th></tr>
</table>

