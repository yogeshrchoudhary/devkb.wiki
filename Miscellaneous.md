# ASP.NET MVC 5 and Web API 2
## Filter overrides
Filter overrides only work on IActionFilter, IExceptionFilter, IAuthorizationFilter, IAuthenticationFilter and IResultFilter. [Ref ASP.NET Web API source code, FilterInfo class, ProcessOverrideFilters](https://github.com/aspnet/AspNetWebStack/blob/master/src/System.Web.Mvc/FilterInfo.cs)
## Custom filters for MVC vs Web API 
Base classes for creating your own custom filters for ASP.NET MVC and Web API reside in different namespaces and have different method signatures. For MVC you need to use the System.Web.Mvc namespace while for Web API you need to use the System.Web.Http.Filters namespace.

# Microsoft test framework
MSTestv2 uses vstest.console.exe as the test runner. MSTestv2 does not support Ordered Tests. However, Ordered Tests are useful for functional UI testing.

However, to use ordered tests with vstest.console.exe you can create a .orderedtest file and provide the sequence of tests in there. This .orderedtest file can be provided as an input to vstest.console.exe.

Also you need to reference Microsoft.VisualStudio.QualityTools.UnitTestFramework instead of Microsoft.VisualStudio.TestPlatform.TestFramework. 

Using both confuses vstest.console.exe (atleast it failed to discover tests in my case seems.)
 
 
# Azure
* Get app insight based on key
```
Get-AzureRmResource -ExpandProperties -ResourceType "microsoft.insights/components" | select -ExpandProperty Properties | select name, instrumentationkey
```
* Useful certifications
  * [AZ-900: Microsoft Azure Fundamentals](https://www.microsoft.com/en-us/learning/exam-az-900.aspx)
  * [AZ-203: Developing Solutions for Microsoft Azure](https://www.microsoft.com/en-us/learning/exam-az-203.aspx)
Nice poster [here](https://query.prod.cms.rt.microsoft.com/cms/api/am/binary/RE2PjDI)
* Other goals - get certified, blog, immigrate
* Useful script to test a website ARM template [here](../../Azure-Snippets/blob/master/deploymentTest.ps1)

# RESTful APIs
* Sample REST api to build a front end against - [here](https://reqres.in/)
* Another set of sample APIs - [HttpBin](http://www.httpbin.org/)

# C#
* Simple regex to validate an email address of the form abc.def@ghijk.lm
```
[a-z].[a-z]+[0-9]*@[\D]+\.\w{2}
```
# Windows command line
* Delete all matching sub-directories.</br>
Go to the `root` directory and enter,
```
FOR /d /r . %d IN (obj) DO @IF EXIST "%d" rd /S /Q "%d"
```
This will delete all sub-directories named `obj`.


# Non-tech stuff
* Useful tool for recording audio-video online - [here](https://www.cam-recorder.com/)