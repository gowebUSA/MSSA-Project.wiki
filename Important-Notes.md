1. [dotnet ef migrations add Initial] using cmd under the project folder on ASP.NET Core MVC 2 (ANCM2) page 214.
<br />Other method is on [ASP.NET Core 3.1 Tutorial](https://docs.microsoft.com/en-us/aspnet/core/tutorials/first-mvc-app/adding-model?view=aspnetcore-3.1&tabs=visual-studio#scaffold-movie-pages) by using Power Shell.
2. The default URL routing logic used by MVC uses a format like [this](https://docs.microsoft.com/en-us/aspnet/core/tutorials/first-mvc-app/adding-controller?view=aspnetcore-3.1&tabs=visual-studio#add-a-controller) to determine what code to invoke:
<br />`/[Controller]/[ActionName]/[Parameters`
<br />The routing format is set in the Configure method in Startup.cs file but modified on ANCM2 page 230.
3. Use Microsoft.EntityFramework.SqlServer version 3.1.1
4. Remove all comments inside @foreach statement under Views/Shared/Components/NavigationMenu/Default.cshtml or else, the menu selection will not work. ANCM2 page 214
5. Remove the connection strings on your appsettings.json file by adding this code when [committing to GitHub](https://help.github.com/en/github/importing-your-projects-to-github/adding-an-existing-project-to-github-using-the-command-line).<br />
`# ignore appsettings configuration files`<br />
`**/appsettings.json`<br />
`**/appsettings.development.json`<br />
`**/appsettings.staging.json`<br />
`**/appsettings.production.json`
6. When creating appsettings.json, you will need to follow instructions from the following:
   * Use the SendEmailNotifications app as an example.
   * [Adding AppSettings.json Configuration](https://ballardsoftware.com/adding-appsettings-json-configuration-to-a-net-core-console-application/) to a .NET Core Console Application
   * Replace the [GUID](https://www.guidgenerator.com/online-guid-generator.aspx).
   * See the Microsoft Docs about [UserSecrets](https://docs.microsoft.com/en-us/dotnet/api/microsoft.extensions.configuration.usersecretsconfigurationextensions.addusersecrets?view=dotnet-plat-ext-3.1).
   * This will reside in your local server. `dotnet user-secrets set MySecret "MySecretValue"`
   <br />Under `C:\Users\goric\AppData\Roaming\Microsoft\UserSecrets` folder.
   * See Dan's [notes](https://github.com/uid100/Settings).
   * See gitignore [pattern format](https://git-scm.com/docs/gitignore#_pattern_format).
7. When [publishing](https://github.com/uid100/Publish-AppService-to-Azure#publish-appservice-to-azure) to Azure for the first time, make sure to chose self-contained in the publishing settings.
   * Ensure that you change the plan to **Free Plan**.
1. If using Virtual Machine SQL Database using SSMS, use the following code:<br />
`"Data Source=20.191.119.182,1433\\MSSQLSERVER;Database=o_maf;User ID=omafsqladmin;Password={put_password_here};Connect Timeout=20;Encrypt=False;TrustServerCertificate=False;ApplicationIntent=ReadWrite;MultiSubnetFailover=False",`
1. Adding a [search bar](https://docs.microsoft.com/en-us/aspnet/core/tutorials/first-mvc-app/search?view=aspnetcore-3.1#add-search-by-genre).
   * When using a dropdown list, use `<select asp-for="AircraftBuno" asp-items="Model.Buno" onchange="this.form.submit()">` to run the javascript. The important part is `onchange="this.form.submit()`.
1. Adding a field.
   * Models/Aircraft.cs
	<br />**Build the app** - very important at this point.
   * AircraftController.cs `[Bind]`
      * Create
      * Edit
      * `("Id, MCN, Buno, SysReason, JobStat, InitiateDate, UDP, Initiator, Discrepancy, 
	IwDate, Worker, CorrAction, Inspector, ComplDate, MxCtrl, MxCtrlNotes")`
   * Views/Aircraft/Index.cshtml
   * Views/Movies/Create.cshtml for initiation only.
   * Views/Movies/Edit&Details.cshtml for all of the properties.
   * Update the SeedData if applicable.
   * Open Package Manager Console (PowerShell), 
      * `Add-Migration MxCtrlNotes`
      * `Drop-Database`
      * `Update-Database`
1. When designing SQL Database, use the following:
   * 1NF 
      * Data into rows
      * Attributes are same datatype across all rows
      * All rows have a primary key (PK)
      * No repeating group
   * 2NF
      * First be in 1NF.
      * All non-key attribute must depend on the entire PK
   * 3NF
      * Frist be in 2NF
      * Remove transitive dependencies
1. Burndown Chart Instructions
   * Downloaded from Coria
   * Each update should rename the file using GWD standard naming convention.
      * Sprint_Burndown_Chart_OMAF_200424 by adding the date at the end of the file for every update.
   * If you don't close an issue, then you will input a ( - ) negative number based on their values.
      * Use the [Legend page No. 2](https://github.com/gowebUSA/MSSA-Project/wiki/Legend) for priority levels.
      * If the value is 4, then you will use -4 for that sprint day when not completing an issue..
         * Changed the value score to list number of tasks in each `issue`.
      * Once you complete that issue, you will double the amount to come down on the chart and reverse the effect of the negative value.
      * The higher the Remaining Effort above the Ideal Trend, the more issue pending.
[![Burndown Chart](https://github.com/gowebUSA/MSSA-Project/blob/master/files/burndown-chart-coria2.png?raw=true)](https://github.com/gowebUSA/MSSA-Project/blob/master/files/burndown-chart-coria2.png?raw=true)
1. ASP.NET Core Identity
   * Follow instructions from https://www.youtube.com/watch?v=egITMrwMOPU&list=PL6n9fhu94yhVkdrusLaQsfERmL_Jh4XmU&index=65.
   * When installing NuGet package Microsoft.AspNetCore.Identity.EntityFrameworkCore, ensure that you are using version 3.1.1.
   * When thrown an error on PMC Update-Database
      * To change the IDENTITY property of a column, the column needs to be dropped and recreated.
      * Comment out double entry for Id property on Migration file. One for Alter Table Column Id and one for Create Column Id.
      * This link helps me understand to comment out double Id property. https://stackoverflow.com/questions/53408175/change-the-identity-property-of-a-column-the-column-needs-to-be-dropped-and-rec
1. Connecting to Azure SQL Server to Visual Studio
   * Use the prefix and the port.
      * `tcp:mssasqlserver.database.windows.net,{port}`
      * Ommit the {port} to include the brackets and replace it with your port.
1. EF Update-Database
   * https://tom-jaeschke.blogspot.com/2019/07/more-than-one-dbcontext-was-found.html
      * Add-Migration myMigration -Context GameContext
      * `update-database -Context GameContext`
1. When creating seed data from another database, do the following:
   * Export data to excel.
   * Text to column to eliminate unnecessary characters.
   * Use the following formulas:
      * `=A152&"{"&B152&"="" "&C152&" "","&D152&"="" "&E152&" "","&H152&"="" "&I152&" "","&F152&"="&G152&""&J152&"},"`
      * Take note that there is a space is you want to show on your text.
      * `"" "&A1&" ""`