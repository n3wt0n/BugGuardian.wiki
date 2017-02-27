# ASP.NET applications

The library supports both Web Forms and MVC applications.

There are 2 **official** projects supporting both WebApp types:
+ [**BugGuardian.MVC**](https://github.com/n3wt0n/BugGuardian.MVC) for Asp.net MVC
+ [**BugGuardian.WebForms**](https://github.com/n3wt0n/BugGuardian.WebForms) for Asp.net WebForms

If you want to manually add automatic bugs interception on any Unhandled Exception, can follow 2 different ways:
+ use the *Application_Error* on Global.asax
+ use an Exception Filer

## Global.asax
This approach works for both new Asp.net application (Web Forms and MVC) and legacy web applications.
Just add this snippet to you Global.asax file and let it work. It intercepts all the Unhandled Exceptions.

```
void Application_Error(Object sender, EventArgs e)
{
    Exception ex = Server.GetLastError();
    using (var creator = new DBTek.BugGuardian.Creator())
    {
        creator.AddBug(ex);
    }
}
```

## Exception Filter
If you don't need to manager a legacy application, you can use an Exception Filter.

You need to implement a class that implement the *IExceptionFilter* interface, something like this:
```
public class BugGuardianFilter : IExceptionFilter
{
    public bool AllowMultiple
        => true;

    public Task ExecuteExceptionFilterAsync(HttpActionExecutedContext actionExecutedContext, CancellationToken cancellationToken)
    {
        using (var creator = new DBTek.BugGuardian.Creator())
        {
            return creator.AddBugAsync(actionExecutedContext.Exception);
        }
    }
}
```

Then, just register it as filter in the *Application_Start* method of *Global.asax*
```
void Application_Start(object sender, EventArgs e)
{
    GlobalConfiguration.Configuration.Filters.Add(new Filters.BugGuardianFilter());
    [...]
    //your code here
    [...]
}
```