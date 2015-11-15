In just a few steps you should be able to configure and implement sitemaps within your ASP.NET MVC5 application. 

+ Create or open an existing MVC5 web application (this will require Visual Studio 2012+)
+ Open the **Package Manager Console** and type Install-Package Mvc5SiteMapBuilder or open your NuGet Browser and search Mvc5SiteMapBuilder and install the package.  The installation should add a default mvc.sitemap.xml file and some shared templates to help get you started.
+ Navigate to Global.asax or Startup.cs (depending on which version of Visual Studio you are using, Startup.cs is recommended) and add the following line:

        Mvc5SiteMapBuilder.SiteMapConfiguration.Init()
                .Build();

  This will build the small Sitemap IoC container required for the sitemap to load.
+ Navigate to your **Views/Shared/_Layout.cshtml** file and add the following line:

        @Html.MvcSiteMap().Menu()


Now if you start the project you should see the sample mvc.sitemap.xml contents rendered in a simple menu ready for your customization.