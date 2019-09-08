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
* Start a local Docker registry i.e. self-hosting a Docker registry
```
docker run -d -p <a-valid-port-number>:5000 --name <whatever-registry-name> registry:2
```
This will pull the Docker repository image for the default Docker 'registry' with label '2' and map localhost:<a-valid-port-number> to the containers port 5000.
* Push an existing image to the locally hosted registry

Step 1: Tag the image for the local registry
```
docker tag <image that was built> localhost:<port-you-mapped>/<new-image-name>
```
Step 2: Push the image to the registry
```
docker push localhost:<port-you-mapped>/<new-image-name>
```
* Simple way to validate your Kubernetes deployment file
```
kubectl apply --validate=true --dry-run=true --filename=<path to your deployment.yaml file>
```
## PowerShell/Azure CLI commands
* Display details about Azure container registry
```
az acr show --name <container registry name>
```
* PowerShell tip: Provide an alias name for a command
```
Set-Alias -Name <new-name> -Value <old name>
```
So for example to open notepad.exe via PowerShell, one would usually type in `notepad.exe` and press `Enter`&crarr;.
To rename the command `notepad.exe` to `note`, you would use
```
Set-Alias -Name note -Value notepad.exe
```
That would allow you to open Notepad by simply typing in `note` and pressing `Enter`&crarr;.

# Azure
* Get app insight based on key
```
Get-AzureRmResource -ExpandProperties -ResourceType "microsoft.insights/components" | select -ExpandProperty Properties | select name, instrumentationkey
```