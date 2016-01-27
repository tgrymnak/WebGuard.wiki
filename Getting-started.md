# Getting Started Guide
## What is WebGuard?

WebGuard is wrapper for HttpApplication which helps you to deal with users authentication via simple interface.

## How do I use WebGuard?

##### 1. Create your own user
```
public class DbUser : IAppUser<int>
{
     public DbUser()
     {
          Roles = new List<string>();
     }

     public int Id { get; set; }

     public string Name { get; set; }

     public IEnumerable<string> Roles { get; set; }

     public string Picture { get; set; }
}
```
##### 2. Rewrite Global.asax.cs with the following, add your own implementation for the abstract methods
```
public class MvcApplication : WebGuard<int, DbUser>
{
     protected void Application_Start()
     {
          AreaRegistration.RegisterAllAreas();
          FilterConfig.RegisterGlobalFilters(GlobalFilters.Filters);
          RouteConfig.RegisterRoutes(RouteTable.Routes);
          BundleConfig.RegisterBundles(BundleTable.Bundles);

          // Configure logger
          LoggerConfig.Configure();
     }

     protected override void ConfigureAntiForgeryToken()
     {
          // Your custom implementation
          throw new NotImplementedException();
     }

     protected override bool CreateUser(string username, string password)
     {
          // Your custom implementation
          throw new NotImplementedException();
     }

     protected override DbUser GetUser(string username)
     {
          // Your custom implementation
          throw new NotImplementedException();
     }

     protected override bool UserExists(string username, string password)
     {
          // Your custom implementation
          throw new NotImplementedException();
     }
}
```

To be continued...