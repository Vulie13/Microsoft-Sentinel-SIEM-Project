# Microsoft-Sentinel-SIEM-Project

## Overview
Deploying a Security Information and Event Management Solution in Azure Cloud, enabling effective monitoring and analysis of security events. Implementing advanced techniques and configurations to enhance the SIEMs capabilities. Providing implementation remediation actions to mitigate and result identity incidents.

## Tools
- Azure Cloud 
- Microsoft Sentinel

## Skills
-	Incident Response and Investigation
-	Threat Identification and assessment
-	Effective Remediation measures
-	Documenting incident findings and remediation actions

### Step 1: Deploy SIEM
-	Create an Azure Cloud Account
-	Open the link (https://github.com/Azure/Azure-Sentinel/tree/master/Tools/Sentinel-All-In-One) and click deploy. The is a custom made All in one Microsoft sentinel that help speed up deployment.
 In figure 1, Enter the subscription and Instance Details then Click “Next”

 <img width="804" height="615" alt="image" src="https://github.com/user-attachments/assets/7f0610b7-25d9-44f7-900e-540e5771cfff" />

Figure 1 : Custom Deployment Basics


In figure 2, Enable Sentinel Health Diagnostics

 <img width="482" height="541" alt="image" src="https://github.com/user-attachments/assets/a8914ea8-2438-4ba2-b958-f2ef9fc47fd3" />

Figure 2 : Settings


In figure 3, Select ALL for the 3 categories

 <img width="890" height="532" alt="image" src="https://github.com/user-attachments/assets/9c4a8b18-08f1-405a-8563-1a1d9572ee27" />

Figure 3 : Content Hub Solutions


In figure 4, Select ALL for the data connectors and Azure Active Directory. These 2 categories ingest all  sources of data and log information in Microsoft sentinel. Click “Review + Create” to deploy the sentinel workspace

 <img width="974" height="538" alt="image" src="https://github.com/user-attachments/assets/49a477a2-7d4d-43ea-af86-8b5680645b37" />

Figure 4 :Data Connectors


In figure 5, deployment is in progress but receive an error for a data connector that requires a license 

 <img width="975" height="522" alt="image" src="https://github.com/user-attachments/assets/9f66d6bc-a652-4413-9475-0c7e17dfe233" />

Figure 5: Sentinel Deployment


 Microsoft sentinel is built on top of the analytics workspace. In figure 6 navigate to resource group, click “Sec-Monitoring” and scroll down to “sec-monitor-log”. Click on the logs and scroll day to “Dignostics setting”. Configure and Save.
 
 <img width="895" height="504" alt="image" src="https://github.com/user-attachments/assets/e371acb6-3e27-4ff4-b4a3-52956d71d4b5" />

Figure 6

 
Navigate to Microsoft Sentinel, In figure 7 on the overview, 3 incidnets are already detected and have different severity.

 <img width="967" height="389" alt="image" src="https://github.com/user-attachments/assets/3b70ef0c-2518-4c2b-819a-a590b7c44ab8" />

Figure 7: Sentinel Overview


In figure 8, are the logs from the sentinel which can be queried using KQL (Kusto Query Language). Data is structured into different table categories into 3,Log Management, Microsoft Sentinel and Custom Logs. Data in the logs can tracks action performed and list who is responsible for the action, location details other properties (<a href="https://github.com/user-attachments/assets/3e2a5481-6a2d-4aa5-b301-f0b9ae0705b7" />image</a>)

<img width="971" height="358" alt="image" src="https://github.com/user-attachments/assets/515e36a5-f31f-4f2f-b4dc-db39b5dc24a4" />

 
Figure 8 : Sentinel Logs



In figure 9, 21 connectors are shown but 16 are connected. The 16 connected can give type of data and logs being ingested

<img width="977" height="411" alt="image" src="https://github.com/user-attachments/assets/4bd60ade-41c3-422f-9ee8-9bb856e694ce" />
 
Figure 9 : Data Connectors


In Figure 10, In order to access the analytics, Microsoft sentinel migrates to defender portal.  There are 142 active rules which come from the templates in the resource group that are automatically deployed 

<img width="974" height="447" alt="image" src="https://github.com/user-attachments/assets/e64018e7-23f5-4ec2-b043-25926b8fb658" />

 
Figure 10 : Analytics – Active Rules

In Figure 11,Anomalies templates were built to be robust by using a lot of data sources and events. The threshold can be altered incase of a lot of False positives

<img width="973" height="443" alt="image" src="https://github.com/user-attachments/assets/d92720c6-b118-4f7a-85fc-8e2eb90ae038" />
 
Figure 11: Analytics – Anomalies


 The User and Entity Behavior Analytics (UEBA) uses AI to detect unusual behavior within the system. In figure 12, navigator to Microsoft sentinel, enable UEBA, select the services and apply. This will use the power of AI.

 <img width="975" height="435" alt="image" src="https://github.com/user-attachments/assets/e87dd413-56d4-4844-b440-5d146a97c22b" />

 
Figure 12 : User and Entity Behavior Analytics

Since AI is enable automation can be used for playbooks, In Figure 13, click “configure permissions” for playbooks, select “SEC-Monitoring” resource group to manage the permissions and apply.

 <img width="970" height="456" alt="image" src="https://github.com/user-attachments/assets/762dcb61-6a8f-4483-9e3a-765c6f0061ef" />

Figure 13 : Playbook Permissions

A watchlist tracks all the IP Addresses from a source or are ingested into Sentinel. In figure 14 from the defender portal, navigate to watchlist and click “add New”. The Name and alias will be Top-IP-Addresses

 <img width="975" height="225" alt="image" src="https://github.com/user-attachments/assets/c70215c7-fa39-4dbc-b079-2deac4021fba" />

Figure 14: Create Watchlist


In figure 15, there are options for the source type, either a local file or Azure storage. For the Project a local file is selected and SearchKey (to optimize query performance) is set to “IpAddress”. Click Review and Create the watchlist

<img width="975" height="551" alt="image" src="https://github.com/user-attachments/assets/7580f19c-ac87-4a67-a436-2b1e6f2881a7" />

 
Figure 15 : Watchlist Source

The watchlist is immediately created and on top of the list. Select “Top-IP-Address” and click View In Logs. In figure 16, the logs are presented in KQL and can view the query syntax (_Getwatchlist(“Top-IP-Address”)) which will used to create analytics rules. Watchlist are easy to modify and can simply add another local file if needed

<img width="973" height="475" alt="image" src="https://github.com/user-attachments/assets/c51a4c56-c6ab-499a-96d0-7cebd682ebb1" />

Figure 16 : Watchlist logs

The analytic rule detects threats from the Tor Network data. In Figure 17, the name of the analytics rule is Successful Sign-Ins From Tor Network, a description is given, the severity is set to “high” and 2 MITRE ATT&CKS are selected which are Initial Access and External Remote Services. Click Next to Set rule logic

 <img width="974" height="541" alt="image" src="https://github.com/user-attachments/assets/da1c7b8d-de60-4e55-890a-2e8240b5e7b3" />

Figure 17 : Create Analytics Rule

In Figure 18, The KQL query is used to create the rule. The watchlist Function is used to retrieve IP addresses from file name Top-IP-Address using the SearchKey IpAddress. The data required should be retrieved from the SigninLogs Table with the below field name. The Rule logic entities are en

 <img width="973" height="446" alt="image" src="https://github.com/user-attachments/assets/de4ae2ac-111e-4e02-8f24-d8339918c68f" />

Figure 18: KQL Query

The Rule logic is enriched by mapping entities recognized by Microsoft sentinel with fields form the KQL query. In Figure 19, Sid is mapped with UserId field from the query. Custom key pair details can be included if they are not recognized by Microsoft sentinen (<a href="https://github.com/user-attachments/assets/ed5160fa-2c4a-4e6e-bbd6-afe1b3a70ea7"/>image</a>)

<img width="830" height="370" alt="image" src="https://github.com/user-attachments/assets/fa155056-f284-4522-8de1-297fc871758a" />

 
Figure 19: Analytics Rule- Enriched

The Alert Format adds a unique field that will be retrieved from the logs. In Figure 20, the generic name and description are used and the unique fields added are IP Address and UserDisplayName respectively. Query scheduling time to run a query is set to every 5 minute (<a href="https://github.com/user-attachments/assets/65d566bd-1618-4997-88e9-141d1fd06e7e"/>image</a>)

<img width="974" height="528" alt="image" src="https://github.com/user-attachments/assets/eb2ff4d7-2931-48d6-b10a-277d484c002f" />
 
Figure 20 : Analytic Alert

In figure 21, the incident alert trigger for the analytics rule is enabled. This will group all IP address and username into the same incident. Click “Review and Create” 

<img width="974" height="398" alt="image" src="https://github.com/user-attachments/assets/3710d627-8ab3-46f2-bbe9-bf096b031499" />
 
Figure 21: Incident Alert Trigger



In figure 22, the analytics rule is successful created.

 <img width="974" height="491" alt="image" src="https://github.com/user-attachments/assets/ce5043b0-fc5e-4559-be00-b0fa18536df8" />

Figure 22: Successful Analytics Creation

#### Create New Account (HACKER)
-	Create new account in Default Directory
-	Role : Security Reader 
-	Access Control in Resource Group :Contributor priviledge

 #### Hacker
- Login with new account
-	Change password
-	Disable diagnostics resource group AND Sentinel
-	Spin up VM for crypto minning- utilize resources



In figure 23, 3 incidents have been recorded and grouped together

<img width="974" height="505" alt="image" src="https://github.com/user-attachments/assets/42d5074f-5141-4d84-8bea-a1a473d6a329" />

 Figure 23 : Incidents

In Figure 24, the incident with the highest severity (solorigate Network Beacon) is selectt to view details in Full. 5 alerts and 5 activities are reported however the evidence shows two entities that are suspicious. An IP address and DNS server. Further investigation produce detail about the country,city etc of the IP address (<a href="https://github.com/user-attachments/assets/afcd6e16-a7b1-4775-80d0-7c41d3740f2b"/>image</a>). IP address is checked if its associated to malicious activity on the abuseIP db website (<a href="https://github.com/user-attachments/assets/afcd6e16-a7b1-4775-80d0-7c41d3740f2b"/>image</a>). The Result were negative confirming that the IP address is not malicious

 <img width="457" height="647" alt="image" src="https://github.com/user-attachments/assets/a780b90c-733c-486a-a92a-256498146ed1" />

Figure 24:Incident Evidence  

## Remediation 
-	Disable created account
-	Activate diagnostic setting
-	Delete the VM
-	Enable audit and health
-	Close incidents (image – closed incidents)



