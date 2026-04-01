# Guide to migrate 

## Setting up service account(Is required only once per OC Cluster)

- **Create service account:** Create a service account in tools namespace by executing the make command from `devops` folder.
`make create-service-account SERVICE_ACCOUNT_NAMESPACE="$TOOLS_NAMESPACE" SERVICE_ACCOUNT_NAME="github-action"`
- **Generate service account token:** Generate a service account token by executing the make command from `devops` folder.
`make generate-service-account-token SERVICE_ACCOUNT_NAMESPACE="$TOOLS_NAMESPACE" SERVICE_ACCOUNT_NAME="github-action"`

## Pre migration setup

### Section1: Temporary Github environment
- Create/Re-use a temporary Github environment(e.g. `TMP | TEMP`)
- Add minimal secrets and variables to the temporary env required to execute pre-migration tasks through GHA.

**Minimal secret setup:**

_Secrets:_
```env
OPENSHIFT_ENV_NAMESPACE=e0a504-dev
SA_TOKEN=
HOST_PREFIX=
MONGODB_URI=
FORMS_SA_USER_NAME=
FORMS_SA_PASSWORD=
```

_Variables:_
```env
BUILD_NAMESPACE=e0a504-tools
OPENSHIFT_CLUSTER_URL=
OPENSHIFT_LICENSE_PLATE=e0a504
FORMIO_CPU_REQUEST=
FORMIO_MEMORY_REQUEST=
FORMIO_MEMORY_LIMIT=
```
### Section2: Provide roles for target namespace

- **Add role edit for Service account on target namespace:** execute the following command from devops folder.
```sh
make add-role-edit-to-service-account NAMESPACE="e0a504-dev" SERVICE_ACCOUNT_NAMESPACE="e0a504-tools" SERVICE_ACCOUNT_NAME="github-action"
```