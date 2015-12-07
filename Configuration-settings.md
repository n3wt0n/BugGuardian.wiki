# Configuration Settings

You have two ways to configure the settings needed by BugGuardian:
+ include the custom config block in the configuration file of the hosting application
+ assign them in the code

### By Configuration file
To assign the settings using the configuration file, just edit the Web.config or the App.config file.

Add this line in the _configSections_ section:
```
<configSections>
    [...]
    <section name="BugGuardianConfiguration" type="DBTek.BugGuardian.Config.BugGuardianConfiguration, DBTek.BugGuardian.Standard" restartOnExternalChanges="false" requirePermission="false" />
    [...]
</configSections>
```

Then, add this block anywhere in the config file:
```
<BugGuardianConfiguration>
    <BugGuardianSettings>
        <add key="Url" value="https://XXXXX.visualstudio.com" />
        <add key="Username" value="USER_NAME" />
        <add key="Password" value="PASSWORD" />
        <!-- Optional: team collection name -->
        <add key="CollectionName" value="DefaultCollection" />
        <add key="ProjectName" value="PROJECT_NAME" />
        <!-- Optional -->
        <add key="AvoidMultipleReport" value="true" />
    </BugGuardianSettings>
</BugGuardianConfiguration>
```

### By Code
Assign configuration setting by code is useful in all the applications where you can't easily change the config file while they are doployed (like Windows Apps and Windows Phone Apps).

To do it by code, you can call the static Configuration Factory and assign all the values:
```
DBTek.BugGuardian.Factories.ConfigurationFactory.SetConfiguration("http://MY_TFS_SERVER:8080/Tfs", "MY_USERNAME", "MY_PASSWORD", "MY_PROJECT");
```
There is also a second overload where you can specify a team project collection name (default: DefaultCollection):
```
DBTek.BugGuardian.Factories.ConfigurationFactory.SetConfiguration("http://MY_TFS_SERVER:8080/Tfs", "MY_USERNAME", "MY_PASSWORD", "MY_COLLECTION", "MY_PROJECT");
```

It's better to place it in the very beginning of your application execution or, if you plan to call the library in a manual manner, just before to call it.

###Parameters###
In both cases, these are the parameters format and meaning.

*Url*: url for the Visual Studio Team Services account (https://yourname.visualstudio.com) or for your on-premises Team Foundation Server host (http(s)://yourhostname:port/tfs, default port is 8080)

*Username*: to use with VSTS, you need to enable the Alternate Credentials and put here the username, for TFS just use a "normal" username. In both cases, the user must have the permission to create work items on the project you want to interact with

*Password*: the password for the user you want to use

*Collection*: optional value. Is the name of the Team Project Collection which contains the Team Project you want to have the bugs created in. Default value is "DefaultCollection"

*Project*: the name of the Team Project in which you want to create the bugs

*AvoidMultipleReport*: optional. When set to true, if the same exception is thrown multiple times it will be reported only once to VSTS/TFS and a counter will increased (in the Bug title and in its history). When set to false, if the same exception is thrown more than once it will be reported every time as a new bug. Default value is true.