### Prepare to get some news
Following this list, you should eventually end up with a web page that lets you fetch news articles from most news sites.


#### Logging in
Getting the access list. Make sure you pick `Sonat Playground` and not `Sonat Production`.  
`$ az account list`

#### Use the returned name to log in
Sets the active account as the context
`$ az account set -s "Sonat Playground"`

#### Create a resource group
You may already have done this, if you have, skip this step, unless you deleted the prior one.   
`$ az group create --name test_{yourName} --location "{AZ location}"?`

#### Create registry
Creating a Docker registry is an important part of container managementl.   
`$ az acr create --name {someRegistry} --resource-group test_{yourName} --sku Basic`
`
#### Login to ACR
`$ az acr login --name {someRegistry}`

#### Get registry url
`$ az acr list --resource-group test_{yourName} --query "[].{acrLoginServer:loginServer}" --output table`.  
***{acrLoginServer:loginServer} should not be replaced.***  

#### Preparing the images
Now that you have all this ready, you need to get the images into {someRegistry}.azurecr.io.   
This is how you do that.   

```shell
$ docker pull coderpews/newspaper-app:0.9
$ docker tag coderpews/newspaper-app:0.9 {yourRepoName}.azurecr.io/newspaper-app:0.9
$ docker push yourRepoName}.azurecr.io/newspaper-app:0.9
$ docker pull scav/newspaper-client:1
$ docker tag scav/newspaper-client:1 {yourRepoName}.azurecr.io/newspaper-client:1
$ docker push {yourRepoName}.azurecr.io/newspaper-client:1

```


#### Create a container and expose it (do this for both containers)
`$ az container create --name {containerName} --image {yourRepoName}.azurecr.io/name:tag --resource-group test_{yourName} --ip-address public --port {5000|80}`

#### Get the IP to reach the containers
Get both IP as they will be needed next.   
`$ az container show --name {containerName} --resource-group test_{yourName}`

#### Go get some news
Go to the IP and port of the frontend container and put the IP and port of the backend into the top box. In the second box, put the domain of a news site, such as nrk.no or tv2.no and wait for it to load. This can take some time, since it fetches 25 articles and prepares them. If it fails, you still succeeded at this point.

#### CLEAN UP
Delete all your stuff.   
`az group delete -n test_{yourName}`