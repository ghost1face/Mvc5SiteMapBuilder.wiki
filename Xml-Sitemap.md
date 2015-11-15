By default, the Mvc5SiteMapBuilder library is depending on an mvc.sitemap.xml file at the root level of your ASP.NET MVC application to load.

Below is a sample xmlSiteMap:

    <?xml version="1.0" encoding="utf-8" ?>
    <mvcSiteMap>
      <mvcSiteMapNode title="Home" controller="Home" action="Index" area="">
        <mvcSiteMapNode title="Contact" controller="Home" action="Contact" area="" />
        <mvcSiteMapNode title="Home" dynamicNodeProvider="SimpleUseTestApplication.SiteMap.CustomNodeProvider, SimpleUseTestApplication" />
        <mvcSiteMapNode title="LogOff" controller="Account" action="LogOff" area="" />
        <mvcSiteMapNode title="About" controller="Home" action="About" area="" >
          <mvcSiteMapNode title="Stuff" controller="Home" action="About" area="" />
        </mvcSiteMapNode>
      </mvcSiteMapNode>
    </mvcSiteMap>

The sitemap file supports a hierarchy of nodes, along with route attributes for defining the URI path.  If **Area** is empty or not provided it will default to the "root" area.  All fields that can be provided in the sitemapnode are:

+ Action
+ Area
+ Clickable
+ Controller
+ Description
+ DynamicNodeProvider
+ Order
+ TargetFrame
+ Title
+ Url