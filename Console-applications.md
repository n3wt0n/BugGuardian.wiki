# Console Applications

If you want to add automatic bugs interception on any Unhandled Exception, you need to register a new *UnhandledExceptionEventHandler*:

```
static void Main(string[] args)
{
    AppDomain.CurrentDomain.UnhandledException += BugGuardianExceptionTrapper;
    [...]
    //your code here
    [...]
}

static void BugGuardianExceptionTrapper(object sender, UnhandledExceptionEventArgs e)
{
    using (var creator = new DBTek.BugGuardian.Creator())
    {                
        creator.AddBug(e.ExceptionObject as Exception);
    }
}
```
