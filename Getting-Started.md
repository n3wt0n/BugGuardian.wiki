# Getting Started

**BugGuardian** is a library written in C#, using the Shared Project format, and it supports any application using .Net Framework 4 and above as well ass UWP apps (Windows 10) and .Net Core.

It automates the process of handling unhandled exceptions allowing to report them to Team Project hosted on Visual Studio Online (*VSO*) or Team Foundation Server 2015 (*TFS*).

###Bug fields
The Bug work iteam on VSO and TFS has several fields. BugGuardian uses the followings:

*Title*: used for the exception type and its source

*Tags*: every bug opened by BugGuardian is marked with a "BugGuardian" tag

*Repro steps*: used for the Stack Trace(s)

*System info*: used to put some info about the app hosting platform (the available info depend on the type of application monitored)

###Sync vs Async
The *Creator* class is the entry point of the library. It offers two different versions of the *AddBug* method, one is sync and the other is async (called *AddBugAsync*).

You can use one or the other based on your need, but note that also the sync version can impact on your app performances or blocks your UI. (As any slow synchronous call does...)

###VSO vs TFS
If you want to target a Team Foundation Server 2015 team project, you don't have to do special things. 
If you instead are targeting a Visual Studio Online hosted team project, remember to enable the **Alternate Credentials** and to use that username/password combination in your configuration settings.

BugGuardian doesn't support TFS versions before the 2015 because it uses the REST APIs and they are not available in the previous versions of TFS. 

###IoC and Dependency Injection
While all the examples in this wiki use the "normal" approach, you can of course use your favorite IoC container and dependency injection techniques.

To do that, just use the *ICreator* interface provided by the BugGuardian library.