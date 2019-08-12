# ASP.NET MVC 5 and Web API 2
## Filter overrides
Filter overrides only work on IActionFilter, IExceptionFilter, IAuthorizationFilter, IAuthenticationFilter and IResultFilter. [Ref ASP.NET Web API source code, FilterInfo class, ProcessOverrideFilters](https://github.com/aspnet/AspNetWebStack/blob/master/src/System.Web.Mvc/FilterInfo.cs)
## Custom filters for MVC vs Web API 
Base classes for creating your own custom filters for ASP.NET MVC and Web API reside in different namespaces and have different method signatures. For MVC you need to use the System.Web.Mvc namespace while for Web API you need to use the System.Web.Http.Filters namespace.

# Docker
## Useful commands
* Remove an image
```
docker image rm <image id>
```
* Cleanup unused images
```
docker image prune
```
* Cleanup stopped containers
```
docker container prune
```
* Build an image
```
docker build -t <repo name> .
```
where -t specifies tag and the dot (.) specifies the path of the directory to use

# Azure
* Get app insight based on key
```
Get-AzureRmResource -ExpandProperties -ResourceType "microsoft.insights/components" | select -ExpandProperty Properties | select name, instrumentationkey
```