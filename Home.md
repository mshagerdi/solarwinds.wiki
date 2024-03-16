### Trigger action every time a member status goes down in a group

I make an alert to email me if any group member status goes down (even when there were other nodes in the group that went down before), I write my solution down here and wish it can help you.

![image](https://github.com/mshagerdi/solarwinds/assets/6802411/f396570a-a046-405c-8909-6f1cd8596ce6)

1. Make a custom property for groups as **text**. (e.g. chng_date)

![image](https://github.com/mshagerdi/solarwinds/assets/6802411/87b90559-b0f6-4e7e-b7d6-046321234441)

2. Make an alert for groups:

Select I want to alert on to **Custom SWQL Alert (Advanced)**
Set up your SWQL condition to **Groups**
And write the following code:
I**NNER JOIN Orion.ContainerMembers cm ON Groups.ContainerID = cm.ContainerID**
**INNER JOIN ORION.Nodes n ON n.NodeID = cm.MemberPrimaryID**
**INNER JOIN ORION.Events e ON n.NodeID = e.NetworkNode**

**WHERE NOT Groups.Status = 1 AND Groups.name LIKE '%-SITE%' AND n.Status = 2 AND e.EventType = 1 AND (datetime(Groups.customproperties.chng_date) < tolocal(e.EventTime) OR datetime(Groups.customproperties.chng_date) IS NULL)**

-- I made groups with "-SITE" identifier so I add Groups.name LIKE '%-SITE%’ to recognize them.

-- datetime(Groups.customproperties.chng_date) IS NULL) is made the alert trigger for first time that chng_date field is empty

![image](https://github.com/mshagerdi/solarwinds/assets/6802411/f741390e-cc8f-4a97-b4b2-0f72578a319d)

In reset condition select **Create a special reset condition for this alert ➟ Copy condition from trigger** (It should be the same as setting to **No reset condition – Trigger this alert each time the trigger condition is met** but I had some problems with that and I don't know why):
**INNER JOIN Orion.ContainerMembers cm ON Groups.ContainerID = cm.ContainerID**
**INNER JOIN ORION.Nodes n ON n.NodeID = cm.MemberPrimaryID**
**INNER JOIN ORION.Events e ON n.NodeID = e.NetworkNode**

**WHERE NOT Groups.Status = 1 AND Groups.name LIKE '%-SITE%' AND n.Status = 2 AND e.EventType = 1 AND (datetime(Groups.customproperties.chng_date) < tolocal(e.EventTime))**

![image](https://github.com/mshagerdi/solarwinds/assets/6802411/bcebb143-cdc4-4844-9186-0dbce22b7221)

In Trigger Actions add an action to change the chng_date value to **Sortable Date** (${N=Generic;M=S}).
![image](https://github.com/mshagerdi/solarwinds/assets/6802411/35330e4c-0375-4473-a3d4-51b6e6443051)

And add Send an Email/Page action with the subect:
**${N=SwisEntity;M=Name} Status is ${N=SwisEntity;M=StatusDescription} at ${N=Alerting;M=AlertTriggerTime;F=DateTime}**

               And the Message:

**${N=Generic;M=DateTime;F=DateTime}**

**NODES:**

**${SQL:SELECT cast(cast([GroupMemberFullName]as varchar(max)) + '' + ' ' + '-' + ' ' as XML), cast(cast([GroupMemberStatusName]as varchar(max)) + '' + CHAR(10) + CHAR(13) as XML) FROM  [SolarWindsOrion].[dbo].[Containers_AlertsAndReportsData] where   GroupID=${GroupID}  FOR XML PATH('')}**

![image](https://github.com/mshagerdi/solarwinds/assets/6802411/f91eb9d7-1384-4b33-b25d-ae096cba5cbf)

3. Make reset alert for groups (to reset the groups which went up before generating jira) (I preferred to set **Evaluate the trigger condition every 59 seconds**)

Select I want to alert on to **Custom SWQL Alert (Advanced)**
Set up your SWQL condition to **Groups**
And write the following code:
**INNER JOIN Orion.ContainerMembers cm ON Groups.ContainerID = cm.ContainerID**
**INNER JOIN ORION.Nodes n ON n.NodeID = cm.MemberPrimaryID**
**INNER JOIN ORION.Events e ON n.NodeID = e.NetworkNode**

**WHERE Groups.Status = 1 AND Groups.name LIKE '%-SITE%' AND n.Status = 1 AND e.EventType = 5 AND (datetime(Groups.customproperties.chng_date) < tolocal(e.EventTime))**

![image](https://github.com/mshagerdi/solarwinds/assets/6802411/0fec6476-41cf-4430-9b1a-20c6001c9936)

In reset condition select **No reset condition – Trigger this alert each time the trigger condition is met**:
![image](https://github.com/mshagerdi/solarwinds/assets/6802411/efaef8f2-140f-45ce-ae42-5583dc35fcfa)

In Trigger Actions add an action to change the chng_date value to **Sortable Date** (${N=Generic;M=S}).
![image](https://github.com/mshagerdi/solarwinds/assets/6802411/a98a9647-141e-4436-840d-ae75fbd453a4)

And leave other fields as default.




For better show you can use the code below in your email message as HTML:

**<html><head><style type="text/css">/*<![CDATA[*/table, th, td {border-collapse: collapse; border: 1px solid black; padding: 5px;} th {padding: 15px; text-align: center; background-color: #f1f1c1;} tr:nth-child(even) {background-color: #f2f2f2;} table {white-space: nowrap;} .red {color: red;}/*]]>*/</style></head><body><p>NODES (<a href="https://{YOUR SERVER IP ADDRESS}/Orion/NetPerfMon/ContainerDetails.aspx?NetObject=C:${N=SwisEntity;M=ContainerID}">${N=SwisEntity;M=Name}</a>):</p><table>${SQL:select (select 'STATUS' as th for xml path(''), type), (select 'Node Name' as th for xml path(''), type) union all select (SELECT CASE WHEN NOT [GroupMemberStatusName] = 'up' THEN 'red' END as [@class],(select cast([GroupMemberStatusName]as varchar(max)) for xml path(''))FOR XML PATH('td'), type), (SELECT CASE WHEN NOT [GroupMemberStatusName] = 'up' THEN 'red' END as [@class],(select cast([GroupMemberFullName]as varchar(max)) for xml path(''))FOR XML PATH('td'), type) from [SolarWindsOrion].[dbo].[Containers_AlertsAndReportsData] where GroupID=${GroupID} for xml path('tr')}</table>**
**</body></html>**
![image](https://github.com/mshagerdi/solarwinds/assets/6802411/d7d28b55-0d25-4d98-80b6-5e38246a2aef)
