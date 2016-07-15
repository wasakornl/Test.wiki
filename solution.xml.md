File: solution.xml

XML File

	1:	<?xml version="1.0"?>
	2:	
	3:	<solution version="2.0">
	4:	  <author>xs:string</author>
	5:	  <method>xs:string</method>
	6:	  <timetable>
	7:	    <humanResource id="xs:integer">
	8:	      <task id="xs:integer">
	9:	        <date>xs:integer</date>
	10:	        <startTime>xs:integer</startTime>
	11:	        <taskDuration>xs:integer</taskDuration>
	12:	        <transportationMode id="xs:integer"/>
	13:	        <contract id="xs:integer"/>
	14:	      </task>
	15:	      ⁞
	16:	    </humanResource>
	17:	    ⁞
	18:	  </timetable>
	19:	</solution>

 1.7.2.	Description

The solution.xml file presents a single solution obtained by the solver. It contains the timetable for the tasks and staff contained in the given problem instance.

 1.7.3.	Details

<table>
<tr>
    <th>Line</th>
    <th>Field</th>
    <th>Attribute</th>
    <th>Description</th>
  </tr>
<tr><td>4:</td><td>author</td><td>-</td><td>Author of the method of the solution.</td></tr>
<tr><td>5:</td><td>method</td><td>-</td><td>Name of the method of the solution.</td></tr>
<tr><td>6:</td><td>timetable</td><td></td><td>The timetable organized by staff then tasks.</td></tr>
<tr><td>7:</td><td>humanResource</td><td>id</td><td>Id of the staff member.</td></tr>
<tr><td>8:</td><td>task</td><td>id</td><td>If of the task performed by the given staff member.</td></tr>
<tr><td>9:</td><td>date</td><td>-</td><td>Date of the task.</td></tr>
<tr><td>10:</td><td>startTime</td><td>-</td><td>Time that the staff member should arrive at the task location.</td></tr>
<tr><td>11:</td><td>taskDuration</td><td>-</td><td>Duration of the task.</td></tr>
<tr><td>12:</td><td>transportationMode</td><td>id</td><td>Transportation mode that the staff member should use.</td></tr>
<tr><td>13:</td><td>contract</td><td>id</td><td>Contract chosen for the staff member.</td></tr>
</table>
