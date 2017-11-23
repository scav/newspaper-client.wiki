### Before we start, we need to do some preparations with the CLI.

#### Logging in
    $ az account list

#### Use the returned name to log in
    $ az account set -s "The Returned Name"

#### Create a resource group
`$ az group create --name fagdagResource --location "South Central US"?`

#### Create registry
    $ az acr create --name fagdagRegistry --resource-group fagdagResource --sku Basic

#### Login to ACR
    $ az acr login --name fagdagRegistry

Get registry url
    $ az acr list --resource-group dag-test --query "[].{acrLoginServer:loginServer}" --output table

#### Create a container and expose it (do this for both containers)
    $ az container create --name newsapp --image repo/name:tag --resource-group fagdagResource --ip-address public --port 1000

#### Get the IP to reach the containers
    $ az container show --name mycontainer --resource-group fagdagResource