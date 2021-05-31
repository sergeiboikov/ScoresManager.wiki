### Step 1. Deploy database
1. Clone the repo to the local folder
2. Open the file "ScoresManager.DB\ScoresManager.DB.sln" in Visual Studio
3. Build the project and deploy the "ScoresManager" database on an Azure SQL server

### Deploy powerapps app
1. Open https://make.powerapps.com/
2. Use "Import Canvas App" and select the file "ScoresManager.PowerApps\ScoresManager_20210505124510.zip" from cloned repo
3. Use "ScoresManager" DB as a source database for the canvas app

### Deploy Power BI report
1. Download Power BI Desktop application from https://powerbi.microsoft.com/en-us/downloads/
2. Open the file "ScoresManager.PowerBI\Dashboard.bpix" in Power BI Desktop
3. Use "ScoresManager" DB as a source database for the Power BI dashboard