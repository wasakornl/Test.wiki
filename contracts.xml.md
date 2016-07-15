File: contracts.xml

XML File

	1:	<?xml version="1.0"?>
	2:	
	3:	<contracts version="2.0">
	4:	  <contract id="xs:integer">
	5:	    <payments>
	6:	      <payByHour rate="xs:float" minimumPayment="xs:float"
	7:	                 overtime="xs:float"/>
	8:	      <payByTasks>
	9:	        <standardWage rate="xs:float"/>
	10:	        <wage taskId="xs:integer" rate="xs:float"/>
	11:	        ⁞
	12:	      </payByTasks>
	13:	      <payByTaskHours>
	14:	        <standardWage rate="xs:float" minimumPayment="xs:float"
	15:	                      overtime="xs:float"/>
	16:	        <wage taskId="xs:integer" rate="xs:float" minimumPayment="xs:float"
	17:	              overtime="xs:float"/>
	18:	        ⁞
	19:	      </payByTaskHours>
	20:	      <payByTravelHours>
	21:	        <standardWage rate="xs:float" minimumPayment="xs:float"/>         
	22:	        <wage taskId="xs:integer" rate="xs:float" minimumPayment="xs:float"/>
	23:	        ⁞
	24:	      </payByTravelHours>
	25:	      <costMatrix id="xs:integer"/>
	26:	    </payments>
	27:	    <workingHour min="xs:float" max="xs:float" overtime="xs:float"/>
	28:	    <inProbation/>
	29:	  </contract>
	30:	
	31:	</contracts>

 1.4.2.	Description

The contracts.xml file presents all the information regarding staff payment and work regulations. Each worker is allowed to have more than one contract.

 1.4.3.	Details

<table>
<tr>
    <th>Line</th>
    <th>Field</th>
    <th>Attribute</th>
    <th>Description</th>
  </tr>
<tr> <td>4:</td> <td>contract</td> <td>id</td> <td>Id of a given contract. </td></tr>
<tr> <td>5:</td> <td>payments</td> <td>-</td> <td>Indicates how the wage is calculated for the owner of the given contract. </td></tr>
<tr> <td>6:</td> <td>payByHour</td> <td>-</td> <td>Payment mode that considers paying a fixed hourly wage for a staff member regardless of the task he performs. </td></tr>
<tr> <td>6:</td> <td>payByHour</td> <td>rate</td> <td>The hourly rate. </td></tr>
<tr> <td>6:</td> <td>payByHour</td> <td>minimumPayment</td> <td>The minimum amount that should be paid for a task. </td></tr>
<tr> <td>7:</td> <td>payByHour</td> <td>overtime</td> <td>The overtime rate. </td></tr>
<tr> <td>8:</td> <td>payByTasks</td> <td>-</td> <td>Payment mode that considers paying different fixed wages according to the tasks performed. A fixed value is used for each task. </td></tr>
<tr> <td>9:</td> <td>standardWage</td> <td>rate</td> <td>The standard price for a task. Any task not listed is considered to have this value. </td></tr>
<tr> <td>10:</td> <td>wage</td> <td>taskId</td> <td>The id of a given task. </td></tr>
<tr> <td>10:</td> <td>wage</td> <td>rate</td> <td>The price for the given task. </td></tr>
<tr> <td>13:</td> <td>payByTaskHours</td> <td>-</td> <td>Payment mode that considers paying different hourly wages according to the tasks performed. </td></tr>
<tr> <td>14:</td> <td>standardWage</td> <td>rate</td> <td>The standard price for a task. Any task not listed is considered to have this value. </td></tr>
<tr> <td>14:</td> <td>standardWage</td> <td>minimumPayment</td> <td>Minimum payment to be made for performing a task. >Default value: 0.0. </td></tr>
<tr> <td>15:</td> <td>standardWage</td> <td>overtime</td> <td>Rate to be paid in case of overtime. Default value: same as the attribute 'rate'. </td></tr>
<tr> <td>16:</td> <td>wage</td> <td>taskId</td> <td>The id of a given task. </td></tr>
<tr> <td>16:</td> <td>wage</td> <td>rate</td> <td>The payment rate for a task. </td></tr>
<tr> <td>16:</td> <td>wage</td> <td>minimumPayment</td> <td>Minimum payment to be made for performing a task. Default value: 0.0. </td></tr>
<tr> <td>17:</td> <td>wage</td> <td>overtime</td> <td>Rate to be paid in case of overtime. Default value:  same as the attribute 'rate'. </td></tr>
<tr> <td>20:</td> <td>payByTravelHours</td> <td>-</td> <td>Payment mode that considers paying a staff member for the hours spend travelling. </td></tr>
<tr> <td>21:</td> <td>standardWage</td> <td>rate</td> <td>The standard hourly rate for a travel to a task. Any task not listed is considered to have this value. </td></tr>
<tr> <td>21:</td> <td>standardWage</td> <td>minimumPayment</td> <td>Minimum payment to be made for travelling. Default value: 0.0. </td></tr>
<tr> <td>22:</td> <td>wage</td> <td>taskId</td> <td>The id of a given task. </td></tr>
<tr> <td>22:</td> <td>wage</td> <td>rate</td> <td>The hourly rate for a travel to a task. </td></tr>
<tr> <td>Line</td> <td>Field</td> <td>Attribute</td> <td>Description
<tr> <td>22:</td> <td>wage</td> <td>minimumPayment</td> <td>Minimum payment to be made for performing a task. Default value: 0.0. </td></tr>
<tr><td>25:</td> <td>costMatrix</td> <td>id</td> <td>Id of the matrix containing the payment costs for all possible tasks. </td></tr>
<tr> <td>27:</td> <td>workingHours</td> <td>min/max</td> <td>Minimum and maximum working hours allowed for the staff member during the timetabling period. </td></tr>
<tr> <td>27:</td> <td>workingHour</td> <td>overtime</td> <td>Maximum overtime hours allowed for the given staff member. Default value: 0.0. </td></tr>
<tr> <td>28:</td> <td>inProbation</td> <td>-</td> <td>Indicated that, for the contract, the given staff member is in probation period. </td></tr>
</table>

