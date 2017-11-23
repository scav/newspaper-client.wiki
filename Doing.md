### Before we start, we need to do some preparations with the CLI.

#### Logging in
Getting the access list. Make sure you pick `Sonat Playground` and not `Sonat Production`
`$ az account list`

#### Use the returned name to log in
Sets the active account as the context
`$ az account set -s "Sonat Playground"`

#### Create a resource group
You may already have done this, if you have, skip this step, unless you deleted the prior one.
`$ az group create --name fagdagResource --location "South Central US"?`

#### Create registry
Creating a Docker registry is an important part of container managementl
`$ az acr create --name fagdagRegistry --resource-group fagdagResource --sku Basic`
`
#### Login to ACR
`$ az acr login --name fagdagRegistry`

####Get registry url
`$ az acr list --resource-group fagdagResource --query "[].{acrLoginServer:loginServer}" --output table`

#### Preparing the images
Now that you have all this ready, you need to get the images into {yourRepoName}.azurecr.io.

```shell
$ docker pull coderpews/newspaper-app:0.9
$ docker tag coderpews/newspaper-app:0.9 {yourRepoName}.azurecr.io/newspaper-app:0.9
$ docker push yourRepoName}.azurecr.io/newspaper-app:0.9
$ docker pull scav/newspaper-client:1
$ docker tag scav/newspaper-client:1 {yourRepoName}.azurecr.io/newspaper-client:1
$ docker push {yourRepoName}.azurecr.io/newspaper-client:1

```

- push them to {yourRepoName}.azurecr.io/name:tag

#### Create a container and expose it (do this for both containers)
`$ az container create --name newsapp --image {yourRepoName}.azurecr.io/name:tag --resource-group fagdagResource --ip-address public --port 1000`

#### Get the IP to reach the containers
`$ az container show --name mycontainer --resource-group fagdagResource`