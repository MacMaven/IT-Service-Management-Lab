# ServiceNow ITSM Workflow Simulation

**Project Type:** IT Service Management (ITSM) Simulation  
**Tools Used:** ServiceNow Platform, Incident Management, SLA Management, Reporting Module  
**Skills Demonstrated:** Incident Lifecycle Management, SLA Tracking, User Administration, Reporting & Analytics  


## Overview

This project demonstrates the complete incident lifecycle within a ServiceNow environment.  
It simulates a real-world IT support workflow, showing how a ticket is created, assigned, tracked against Service Level Agreements (SLAs), and finally included in performance reports.

The goal is to provide a clear, step-by-step visualization of standard ITSM processes.

## Tools & Modules

- ServiceNow Platform: End-to-end IT Service Management  
- User Administration: Manage users and groups  
- Incident Management: Log, track, and resolve tickets  
- SLA Management: Define and monitor time-based targets  
- Reporting Module: Create dashboards and visualize performance  

## Step-by-Step Process

### 1. Helpdesk Group Configuration  
I created a new assignment group named **"Helpdesk Tier 1"** to handle all incoming user incidents.  
![Helpdesk Group Configuration](https://github.com/Binali2142/IT-Service-Management/blob/main/1.Helpdesk_Group_Details.png)
This group ensures that tickets are automatically routed to the correct support team.


### 2. New Agent Creation  
I added a new user account for **John Smith** under the IT department.  
![New Agent Creation](https://github.com/Binali2142/IT-Service-Management/blob/main/2.New_User_Creation_Form.png)
This allows the agent to receive ticket assignments and log activity within the system.


### 3. Incident Creation & Assignment  
I created **Incident INC0010007** for user **Amina Yusuf** and assigned it to the **Helpdesk Tier 1** group.  
![Incident Creation](https://github.com/Binali2142/IT-Service-Management/blob/main/3.New_Incident_Record_Details.png)
The form captured key details such as the caller, category, and assignment group.


### 4. Activity Logging  
I documented every troubleshooting action in the **Activity Log**, including user verification, issue diagnosis, and resolution notes.  
![Activity Logging](https://github.com/Binali2142/IT-Service-Management/blob/main/4.Incident_Activity_Log_and_History.png)
This ensures a transparent and auditable record of the incident’s progress.


### 5. Agent’s Incident Queue  
I viewed my personal **incident queue** to track all assigned tickets.  
![Agent Queue](https://github.com/Binali2142/IT-Service-Management/blob/main/5.Incident_List_Queue.png)
This helped manage workload and prioritize critical issues effectively.

### 6. Critical Incident SLA  
I configured a **Critical SLA** policy that requires resolution within **2 hours (24x7)**.  
![Critical SLA](https://github.com/Binali2142/IT-Service-Management/blob/main/6.Critical_Incident_SLA_Definition.png)
This SLA automatically monitors response times and triggers escalation if breached.


### 7. Breached SLA Status  
One of the test tickets (**INC0010009**) breached its **1-hour SLA target**.  
![Breached SLA](https://github.com/Binali2142/IT-Service-Management/blob/main/7.Breached_Task_SLA_Status.png)
The SLA dashboard clearly highlighted this as an overdue incident.

### 8. Medium Priority SLA  
I also created an **8-hour SLA** for medium-priority tickets.  
This helps ensure that each incident is resolved according to its business impact.

![Medium SLA](https://github.com/Binali2142/IT-Service-Management/blob/main/8.Medium_Priority_SLA_Definition.png)


### 9. Associated SLAs per Incident  
For some incidents, I attached multiple SLAs — for example, one for **Response Time** and another for **Resolution Time**.  
![Associated SLAs](https://github.com/Binali2142/IT-Service-Management/blob/main/9.Associated_Response_and_Resolution_SLAs.png)
This allows for more detailed SLA tracking and compliance reporting.


### 10. Task SLA (Business Hours)  
I configured the SLA for **INC0010007** to follow **8 AM–5 PM (Weekdays)** working hours.  
![Task SLA Business Hours](https://github.com/Binali2142/IT-Service-Management/blob/main/10.Detailed_Task_SLA_View_8-5_Weekdays_Schedule.png)
The dashboard showed both **actual elapsed time** and **business elapsed time** to measure true SLA compliance.


### 11. Report Configuration  
Using the **Reporting module**, I created a report titled **"Tickets by Priority"** from the Incident table.  
![Report Configuration](https://github.com/Binali2142/IT-Service-Management/blob/main/11.Report_Configuration_Tickets_by_Priority.png)
This helped visualize the distribution of incidents across different priority levels.

### 12. Final Report View  
Finally, I generated a **bar chart report** that displays the total number of incidents per priority.  
![Final Report View](https://github.com/Binali2142/IT-Service-Management/blob/main/12.Tickets_by_Priority_Bar_Chart_Report.png)
This visualization helps identify operational trends and performance issues.


*If you found this helpful, please star the repository to support future ITSM learning projects!*

