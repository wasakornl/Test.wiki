XML file

	<?xml version="1.0"?>
	<humanResources version="2.0">
		<humanResource id="xs:integer">
			<startLocation id="xs:integer"/>
			<endLocation id="xs:integer"/>
			<contracts>
				<contract id="xs:integer"/>
				?
			</contracts>
			<skills>
				<skill id="xs:integer" proficiencyLevel="xs:float" alternative="yes|no" />
				?
			</skills>
			<availabilities>
				<availableAlltheTime/>
				<notAvailable/>
				<available day="xs:integer" from="xs:integer" to="xs:integer"
						preferenceLevel="xs:float"/>
				?
			</availabilities>
			<availableAreas>
				<availableInEveryArea/>
				<notAvailable/>
				<area id="xs:integer" preferenceLevel="xs:float"/>
				?
			</availableAreas>
			<availableTransports>
				<transportationMode id="xs:integer" preferenceLevel="xs:float"/>
			</availableTransports>
			<preferredPartners>
				<hr id="xs:integer" preferenceLevel="xs:float"/>
				?
			</preferredPartners>
		</humanResource>
		?
	</humanResources>

