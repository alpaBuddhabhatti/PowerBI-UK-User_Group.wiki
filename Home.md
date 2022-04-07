Welcome to the PowerBI-UK-User_Group wiki!
Do you like to refresh your PowerBI Imported Dataset whenever you would like to refresh and how many times per day? Or just after refresh data to your Azure Data Lake or Data Warehouse or just after populating to Azure SQL table? There are few possible easier solutions:

Azure Data Factory & Logic Apps
Azure Logic Apps Only
Azure Data Factory Only
Microsoft Workflow
Power Automation
Azure Function
In this blog, I am going to explain, 1st three solutions. Let’s start exploring 1st options, Azure Data Factory & Logic Apps

Here, there are two ADF Pipelines. Pipeline 1 will load data to Azure SQL Table. Once it successfully loaded Pipeline 2 will call Azure Logic Apps to refresh Power BI Imported Dataset. Logic Apps has actions which can either just refresh your PowerBI Dataset or it can add new row to your dataset. This pipeline and workflow you can build it very quickly and very easily with no code or Low code. 

![image](https://user-images.githubusercontent.com/64379307/162095837-af8ea0f7-c10f-4055-abb7-852e64c7a8d8.png)

Pipeline has Lookup activity and If activity which has web activity to refresh power BI dataset Here, Power BI Imported Dataset will refresh once new entry comes to Azure SQL Table. Look up activity is checking based on flag, new data loaded to table or not. If flag is true then and then if activity execute Web activity which refresh power BI using rest API.

![image](https://user-images.githubusercontent.com/64379307/162095890-fa987e47-ad15-47fe-a6f1-976f6e9bc9d8.png)
![image](https://user-images.githubusercontent.com/64379307/162095916-d9226038-73c8-44cf-b2f0-52f06c60a2f3.png)
![image](https://user-images.githubusercontent.com/64379307/162095939-73b62d74-55a9-43c3-b938-23d1262d0bab.png)


Azure Logic Apps Only Now let’s explore second options, here you are just triggering Logic Apps. It can trigger based on time e.g. every minutes or every second. If condition match then workflow perform actions else it does not do anything. Here, Logic Apps has a trigger which is trigger and execute workflow or series of steps when http request is received.



When a http request is received
Action/Actions will execute and it refresh a dataset or add new row in Power BI Dataset.
![image](https://user-images.githubusercontent.com/64379307/162096306-2f6a1467-ddea-4c81-a113-2b7f36546d95.png)


Here logic Apps, get http request and based on that workflow /action will execute. Here only an action which is Refresh a dataset. This action has two parameters Workspace and Dataset. Once successful execution of this Power BI imported Dataset will be refreshed. You can verify it by using Dev.powerbi.com .Here you need to check dataset and its run history.


![image](https://user-images.githubusercontent.com/64379307/162095977-bb42454e-4c43-4b41-a707-b30754ffb1af.png)

Azure Data Factory Only Let’s explore now 3rd options, Here you have ADF pipelines and you do not like to implement Azure Logic Apps, Azure Function or Microsoft Work flow etc.

Create App registration Azure Active Directory and add secret
Create a user group with adding above member
Create Azure Key Vault
Create three secrets to store Tenant Id and Client Id to Client Secret
Create Power BI Dataset
Add Service Principle user group at power BI App => setting =>admin portal=>tenant setting => developer tab Note – this will not available for all user so either you need to ask network admin to do those setting for your Service Principle user group
Create ADF pipeline
Add three web activity to read secret from KV
Add Web activity to generate token using step 8
Add web activity to call Power Bi rest URL to refresh Dataset
![image](https://user-images.githubusercontent.com/64379307/162095959-81ddebf5-8bf6-4249-8add-a6e055c99308.png)
