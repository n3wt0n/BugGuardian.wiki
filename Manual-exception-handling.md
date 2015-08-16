# Manual Exception Handling

In any case and with every kind of application, you can always use BugGuardian to handle your exceptions.

The easiest way is to use it in the catch part of a try/catch block

```
try
{
    //your code here
}
catch (Exception ex
{
    using (var creator = new DBTek.BugGuardian.Creator())
    {
        creator.AddBug(ex);
    }
}
```