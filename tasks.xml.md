File: tasks.xml

XML File

	1:	<?xml version="1.0"?>
	2:	
	3:	<tasks version="2.0">
	4:	  <task id="xs:integer">
	5:	    <priority>xs:integer</priority>
	6:	    <location id="xs:integer"/>
	7:	    <date>"xs:integer"</date>
	8:	    <timeWindow begin="xs:integer" end="xs:integer"/>
	9:	    <preferredTimeWindow begin="xs:integer" end="xs:integer"/>
	10:	    <duration>xs:integer</duration>Eu
	11:	    <humanResources min="xs:integer" max="xs:integer"/>
	12:	    <skillsRequirements>
	13:	      <skill id="xs:integer" proficiencyLevel="xs:float"                 
	14:	             preferenceLevel="xs:float"/>
	15:	      ⁞
	16:	    </skillsRequirements>
	17:	    <staffRequirements>
	18:	      <humanResource id="xs:integer" preferenceLevel="xs:float"/>
	19:	      ⁞
	20:	    </staffRequirements>
	21:	    <relatedTasks>
	22:	      <alternativeTask id="xs:integer"/>
	23:	      <nonOverlappingTask id="xs:integer"/>
	24:	      <requiredTask id="xs:integer"/>
	25:	      <synchronisedTask id="xs:integer">
	26:	        <start min="xs:integer" max="xs:integer"/>
	27:	        <end min="xs:integer" max="xs:integer"/>
	28:	      </synchronisedTask>
	29:	      ⁞
	30:	    </relatedTasks>
	31:	    <value>xs:float</value>
	32:	  </task>
	33:	  ⁞
	34:	</tasks>

 1.5.2.	Description

The tasks.xml file presents the information regarding the visits. It describes where the task must be performed, how and what the requirements are.

 1.5.3.	Details

<table>
<tr>
    <th>Line</th>
    <th>Field</th>
    <th>Attribute</th>
    <th>Description</th>
  </tr>
<tr><td>4:</td><td>task</td><td>id</td><td>Id of a given task. </td></tr>
<tr><td>5:</td><td>priority</td><td>-</td><td>Optional field indicating the priority of a task. Integer value between 0 and 10. </td></tr>
<tr><td>6:</td><td>location</td><td>id</td><td>Id of the location where the task must be performed. </td></tr>
<tr><td>7:</td><td>date</td><td>-</td><td>Field containing the date that the task must be performed.</td></tr>
<tr><td>8:</td><td>timeWindow</td><td>begin/end</td><td>Begin and end of the time window in which the task must commence. </td></tr>
<tr><td>9:</td><td>preferredTimeWindow</td><td>begin/end</td><td>Begin and end of the preferred time window in which the task must commence.</td></tr>
<tr><td>10:</td><td>duration</td><td>-</td><td>The estimated duration of the task. </td></tr>
<tr><td>11:</td><td>humanResources</td><td>min/max</td><td>Minimum/Maximum staff members required to perform the task. </td></tr>
<tr><td>12:</td><td>skillsRequirements</td><td>-</td><td>List of skills required to perform the task. </td></tr>
<tr><td>13:</td><td>skill</td><td>id</td><td>Id of the skill. </td></tr>
<tr><td>13:</td><td>skill</td><td>proficiencyLevel</td><td>Proficiency level required for the skill to be performed. Default value: 0.0.</td></tr>
<tr><td>14:</td><td>skill</td><td>preferenceLevel</td><td>Preference level of the skill. The default value is '1', meaning that in case this field is not present, the skill is mandatory. Default value: 1.0. </td></tr>
<tr><td>17:</td><td>staffRequirements</td><td>-</td><td>A list of required/denied/preferred staff members to performed the given task. </td></tr>
<tr><td>18:</td><td>humanResource</td><td>id</td><td>The id of the staff member. </td></tr>
<tr><td>18:</td><td>humanResource</td><td>preferenceLevel</td><td>The preference level for the staff member. </td></tr>Default value: 1.0. </td></tr>
<tr><td>21:</td><td>relatedTasks</td><td>-</td><td>A list with all the tasks that are related to the given task. </td></tr>
<tr><td>22:</td><td>alternativeTask</td><td>id</td><td>Field indicating a task that may be performed in place of the given task.</td></tr>
<tr><td>23:</td><td>nonOverlappingTask</td><td>id</td><td>Field indicating a task that may not be executed at the same time as the given task.</td></tr>
<tr><td>24:</td><td>requiredTask</td><td>id</td><td>Field indicating a task that should be performed before the given task.</td></tr>
<tr><td>25:</td><td>synchronisedTask</td><td>id</td><td>Field that indicates a task that should be synchronised with the given task. </td></tr>
<tr><td>26:</td><td>start</td><td>min/max</td><td>Indicated that the synchronised task should start in the indicated time window considering the start of the given task as a reference point.</td></tr>
<tr><td>27:</td><td>end</td><td>min/max</td><td>Indicated that the synchronised task should start in the indicated time window considering the end of the given task as a reference point. </td></tr>
<tr><td>31:</td><td>value</td><td>-</td><td>Optional field indicating the value, or profit of a task. Default value: 0. </td></tr>
</table>