# Getting Started

**BugGuardian** is a library written in C#, using the Shared Project format.

It automates the process of handling unhandled exceptions allowing to report them to Team Project hosted on Visual Studio Online (*VSO*) or Team Foundation Server (*TFS*).

###Bug fields
The Bug work iteam on VSO and TFS has several fields. BugGuardian uses the followings:

*Title*: used for the exception type and its source

*Tags*: every bug opened by BugGuardian is marked with a "BugGuardian" tag

*Repro steps*: used for the Stack Trace(s)

*System info*: used to put some info about the app hosting platform (the available info depend on the type of application monitored)