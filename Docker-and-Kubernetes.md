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
* List docker images sorted by their IDs
```
docker image ls --format "{{.ID}}\t{{.Repository}}\t{{.Tag}}\t{{.CreatedSince}}\t{{.Size}}" | Sort-Object
```
Note, `Sort-Object` is a PowerShell cmdlet. The above command produces a tab separated list of images sorted by the image `ID`.
* Simple way to validate your Kubernetes deployment file
```
kubectl apply --validate=true --dry-run=true --filename=<path to your deployment.yaml file>
```
## PowerShell/Azure CLI commands
* To login into AKS registry via Azure CLI PowerShell use
```
az acr login --name <registry-name>
```
where `<registry-name>` is the name of the registry excluding the `azurecr.io` suffix.

* Display details about Azure container registry
```
az acr show --name <container registry name>
```
* Display repositories in the ACR
```
az acr repository list -n <registry-name>
```
Where `registry-name` is the name of the registry excluding the `azurecr.io` suffix.
* Display all clusters in managed AKS
```
az aks list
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

# References
* [PluralSight course](https://app.pluralsight.com/library/courses/azure-container-service-big-picture/table-of-contents)
* [Mark Heath's Docker tutorial](https://youtu.be/7CnXXpOz1MU)
* [Azure Kubernetes Services - Online workshop](https://aksworkshop.io/)
