1. 200330, Installed MVC. Finishes Added Controller, View, Model, Database, and Controller/Actions/Views.
2. 200406, Collections:
   * Connected to SQL Server inside VM on Azure. Deploy SQL Server on Azure (Windows) VM. Currently unable to deploy Azure database server resources. This is a temporary, tested workaround. See Dan's solution at https://github.com/uid100/Deploy-SQLServer-on-Azure-VM.
   * Deployed website to Azure, sd7CadTempVM as computer name. The link for MSSA students for Azure is http://aka.ms/startedu. Followed this [insructions](https://github.com/uid100/Publish-AppService-to-Azure#publish-appservice-to-azure) from MSSA instructor Dan Sullivan as well.
   * Resource: sd7CadTemp
   * Updated the Disclaimer and Privacy statements, copied from usmc.mil and DoD websites.
3. 200407, Changed favicon.ico under wwwroot folder.
4. 200408, Checked and created the submission requirements for [Project Step 12 here](https://github.com/gowebUSA/MSSA-Project/tree/master/ProjectSteps/ProjectStep12). Since Azure SQL Database started working again, I created a new database in Azure `Database Name: sd7omaf`.
5. 200412, Connected Azure SQL Database Server. 
`sd7omaf.database.windows.net`
   * Go to Overview/Set Firewall Settings and change the "Allow Azure services and resources to access this server" to YES.
6. 200413, Started Sprint Planning. Rearranged GitHub and utilizing all the tools in it like the issues and the project tabs.
7. 200415, Added a [search bar](https://docs.microsoft.com/en-us/aspnet/core/tutorials/first-mvc-app/search?view=aspnetcore-3.1) for Buno, SysReason, and JobStat . Republished to Azure.
8. 200415, Added more [fields](https://github.com/gowebUSA/MSSA-Project/issues/13) to make a full maintenance management system.