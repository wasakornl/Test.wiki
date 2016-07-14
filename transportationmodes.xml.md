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



