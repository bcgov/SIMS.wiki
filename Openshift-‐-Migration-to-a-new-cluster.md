# Guide to migrate 

## Setting up tools(Is required only once per OC Cluster)

- **Create service account:** Create a service account in tools namespace by executing the make command from `devops` folder.
`make create-service-account SERVICE_ACCOUNT_NAMESPACE="$TOOLS_NAMESPACE" SERVICE_ACCOUNT_NAME="github-action"`
- **Generate service account token:** Generate a service account token by executing the make command from `devops` folder.
`make generate-service-account-token SERVICE_ACCOUNT_NAMESPACE="$TOOLS_NAMESPACE" SERVICE_ACCOUNT_NAME="github-action"`

## Pre migration setup