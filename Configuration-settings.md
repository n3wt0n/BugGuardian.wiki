# Configuration Settings

To configure the settings needed by the BugGuardian library, you have to assign them in the code

To do it, just can call the static Configuration Factory and assign all the values:
```
DBTek.BugGuardian.Factories.ConfigurationFactory.SetConfiguration("http://MY_TFS_SERVER:8080/Tfs", "MY_USERNAME", "MY_PASSWORD", "MY_PROJECT");
```
There is also a second overload where you can specify a team project collection name (default: DefaultCollection):
```
DBTek.BugGuardian.Factories.ConfigurationFactory.SetConfiguration("http://MY_TFS_SERVER:8080/Tfs", "MY_USERNAME", "MY_PASSWORD", "MY_COLLECTION", "MY_PROJECT");
```

It's better to place it in the very beginning of your application execution or, if you plan to call the library in a manual manner, just before to call it.

###Parameters###
These are the parameters format and meaning.

*Url*: url for the Visual Studio Team Services account (https://yourname.visualstudio.com) or for your on-premises Team Foundation Server host (http(s)://yourhostname:port/tfs, default port is 8080)

*Username*: to use with VSTS, you need to enable the Alternate Credentials and put here the username, for TFS just use a "normal" username. In both cases, the user must have the permission to create work items on the project you want to interact with

*Password*: the password for the user you want to use

*Collection*: optional value. Is the name of the Team Project Collection which contains the Team Project you want to have the bugs created in. Default value is "DefaultCollection"

*Project*: the name of the Team Project in which you want to create the bugs

*AvoidMultipleReport*: optional. When set to true, if the same exception is thrown multiple times it will be reported only once to VSTS/TFS and a counter will increased (in the Bug title and in its history). When set to false, if the same exception is thrown more than once it will be reported every time as a new bug. Default value is true.
  
*AssignToCurrentIteration*: optional. When set to true, when a new WorkItem is created it is assigned to the Current Iteration / Sprint. When set to false, no Iteration / Sprint will be assigned to the Work Item, so it will be visible only with queries. Default value is true.