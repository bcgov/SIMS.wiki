# Guide to migrate 

## One time setup for a new cluster(Does not repeat for all environments)

- **Create service account:** Create a service account in tools namespace by executing the make command from `devops` folder.
`make create-service-account SERVICE_ACCOUNT_NAMESPACE="$TOOLS_NAMESPACE" SERVICE_ACCOUNT_NAME="github-action"`
- **Generate service account token:** Generate a service account token by executing the make command from `devops` folder.
`make generate-service-account-token SERVICE_ACCOUNT_NAMESPACE="$TOOLS_NAMESPACE" SERVICE_ACCOUNT_NAME="github-action"`
**Note:** The token is set to expire every six months and we must regenerate the token and update GH Secret `SA_TOKEN` in repository.
- **SFTP Access from new cluster**: Request to allow OC cluster IPs to access SFTP Server.


## Pre migration setup

### Section1: Temporary Github environment
- Create/Re-use a temporary Github environment(e.g. `TMP | TEMP`)
- Add minimal secrets and variables to the temporary env with values copied from an equivalent existing environment(DEV TEST STG PROD).

**Minimal secret setup:**

_Secrets:_
```env
OPENSHIFT_ENV_NAMESPACE=e0a504-dev
SA_TOKEN=
HOST_PREFIX=
MONGODB_URI=
FORMS_SA_USER_NAME=
FORMS_SA_PASSWORD=
S3_ACCESS_KEY_ID=
S3_SECRET_ACCESS_KEY=
ZONE_B_SFTP_SERVER=
ZONE_B_SFTP_SERVER_PORT=
ZONE_B_SFTP_USER_NAME=
ZONE_B_SFTP_PRIVATE_KEY_PASSPHRASE=
ZONE_B_SFTP_PRIVATE_KEY_VALUE=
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

### Section 3: Add new cluster IPs to S3 bucket Policy for the user
Dev user name: sims-dev
Test user name: sims-test
Staging user name: sims-staging
Prod user name: sims-prod
<img width="685" height="362" alt="image" src="https://github.com/user-attachments/assets/a6634422-6aef-4f46-a6a6-32bdafeab4e4" />

Refer to wiki: https://github.com/bcgov/SIMS/wiki/ObjectStorage-Config