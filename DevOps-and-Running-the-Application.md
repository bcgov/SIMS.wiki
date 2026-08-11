# DevOps

This document will explain DevOps setup and utilities for AEST/SIMS project.

N.B: ROOT means repository root directory

## Table of Content

- [DevOps](#devops)
  - [Table of Content](#table-of-content)
  - [Prerequisites](#prerequisites)
  - [Local Development](#local-development)
  - [OpenShift](#openshift)
    - [OpenShift Login](#openshift-login)
    - [OpenShift Infrastructure](#openshift-infrastructure)
    - [OpenShift Template files](#openshift-template-files)
    - [OpenShift generate SA token](#openshift-generate-sa-token)
      - [Database](#database)
    - [OpenShift Setup](#openshift-setup)
      - [Initial Setup](#initial-setup)
      - [SFTP Setup](#sftp-setup)
      - [ClamAV setup](#clamav-setup)
      - [Crunchy setup](#crunchy-setup)
      - [Secrets Setup](#secrets-setup)
      - [FORMS Setup](#forms-setup)
        - [Build and Deploy](#build-and-deploy)
          - [Build Forms](#build-forms)
          - [Deploy Forms](#deploy-forms)
        - [Formio Definition Deployment](#formio-definition-deployment)
      - [Redis Setup](#redis-setup)
      - [Deploy API, Web, Workers, Queue-consumers](#deploy-api-web-workers-queue-consumers)
      - [Crunchy Backup and Restore](#crunchy-backup-and-restore)
      - [Postgres major version upgrade steps](#postgres-major-version-upgrade-steps)
  - [Troubleshooting and Additional Context](#troubleshooting-and-additional-context)
    - [Some Additional Commands](#some-additional-commands)
    - [Redis cluster failing to recover](#redis-cluster-failing-to-recover)
      - [Partial cluster failure recovery](#partial-cluster-failure-recovery)
      - [Total cluster failure recovery](#total-cluster-failure-recovery)
    - [Pod disruption budget and Pod replicas](#pod-disruption-budget-and-pod-replicas)

## Prerequisites

1. OpenShift namespace
2. [OpenShift Client (OC CLI)](https://docs.openshift.com/container-platform/4.2/cli_reference/openshift_cli/getting-started-cli.html#cli-installing-cli_cli-developer-commands)
3. Keycloak realm
4. [Docker](https://store.docker.com/search?type=edition&offering=community) (for local development only)
5. Make cmd (for local development only - windows users) 
  - 5.1 Install Chocolatey first in order to install 'make'. In a CMD terminal execute:
```
@"%SystemRoot%\System32\WindowsPowerShell\v1.0\powershell.exe" -NoProfile -InputFormat None -ExecutionPolicy Bypass -Command "[System.Net.ServicePointManager]::SecurityProtocol = 3072; iex ((New-Object System.Net.WebClient).DownloadString('https://community.chocolatey.org/install.ps1'))" && SET "PATH=%PATH%;%ALLUSERSPROFILE%\chocolatey\bin"
```
or refer to: https://docs.chocolatey.org/en-us/choco/setup
  - 5.2 Install make using the commmand: 
```
choco install make
```
6. Test cmd (you can comment out when using as well - windows users)

## Local Development

1. Clone repo to the local machine `git clone https://github.com/bcgov/SIMS`
2. Create a .env file in the repository root dir, for reference check Documents/DEVS/.env on Microsoft Teams files. Then run all make commands from the `/sources` dir (see below). Note, [Git Bash](https://git-scm.com/install/windows) is recommended for Windows users.
3. To build the application: `make local-build`
4. To run all web+api+DB: `make local`
5. To stop all application stack: `make stop`
6. To clean all applications including storage: `make local-clean`
7. To run database only: `make postgres`
8. To run api with database: `make local-api`
9. Shell into local api container: `make api`
10. Run api test on Docker: `make test-api`
11. To run local redis: `make local-redis` or `make redis` (local redis is required to run the application)
12. To run queue-consumers in local docker: `make queue-consumers`
13. To run forms in local docker: `make forms`
14. To run clamav in local docker: `make clamav`

### Tips and Tricks
#### ClamAV won't start
If you get the following error when building/running ClamAV:
```
Starting Freshclamd
Starting ClamAV
ERROR: Incorrect argument format for option LogFileUnlock
ERROR: Can't open/parse the config file /etc/clamav/clamd.conf
Socket for clamd not found yet, retrying (0/1800) ...ClamAV update process started at Tue Aug 11 22:15:52 2026
```
It's because there is an issue parsing clamd.conf. In particular it can have issues with the comments in the file. Try removing all comments and rebuilding. Make sure you revert the file changes after so they aren't accidentally committed.

## For Camunda

1. To make Camunda `make camunda` from sources
2. run `npm i` from packages/backend/workflows
3. To deploy workflows `make deploy-camunda-definitions` from `SIMS/sources` or `npm run deploy` from packages/backend/workflows folder

## For Web (If not using `make local`)

1. run `npm i` from packages/web folder
2. To run web `npm run serve` from the packages/web folder

## For Backend (API + Workers + Others) (If not using `make local`)

1. run `npm i` from packages/backend
2. `npm run start:[dev][debug] [workers][api][other]`

## OpenShift

OpenShift is cloud-native deployment platform to run all our application stacks. The OpenShift (oc) CLI is required to run any OpenShit operation from local machine or OpenShift web console.

### OpenShift Login

- Developer need an account on OpenShift 4 cluster managed by BC Gov.

- Copy temporary token from web console and use
  `oc login --token=#Token --server=https://api.silver.devops.gov.bc.ca:6443`

- After login please verify all the attached namespaces: `oc projects`

- Select any project: `oc project #ProjectName`

### OpenShift Infrastructure

- Application images are building on a single namespace (tools namespace)

- Images are promoted to different environment using Deployment Config.

- All application secrets and configs are kept in OpenShift Secret and config maps. Theses values are injected to target application through deployment config.

- [BC Government OpenShift DevOps Security Considerations](https://docs.developer.gov.bc.ca/devops-security-considerations/)

### OpenShift Template files

Under `ROOT/devops/openshift/`, all the OpenShift related template files are stored.
- `api-deploy.yml`: Api deployment config template.
- `db-migrations-job.yml`: DB migrations job template.
- `docker-build.yml`: Generic builder template.
- `forms-build.yml`: Formio builder template.
- `forms-deploy.yml`: Formio deployment config template.
- `init-secrets.yml`: Init secrets to setup the initial environment setup on Openshift.
- `networkpolicy.yml`: Security on the network policy on openshift template.
- `queue-consumers-deploy.yml`: Queue Consumers deployment config template.
- `security-init.yml`: Network and security polices template to enable any namespace for application dev.
- `web-deploy.yml`: Web app deployment config template.
- `workers-deploy.yml`: Workers deployment config template.

### Openshift generate SA token
The openshift SA token is used by CI/CD to connect openshift cluster to perform all operations in openshift(e.g. deployments). 
This token once generated is valid only for six months and expires after that. 
Once an SA token is expired, please follow these steps to generate a new token and replace the same with existing token. 

**STEP1:** Execute the following command from devops folder to generate new token.
```cmd
make generate-service-account-token SERVICE_ACCOUNT_NAMESPACE="e0a504-tools" SERVICE_ACCOUNT_NAME="github-action"
```
**STEP2:** Update the repository secret `SA_TOKEN` with the new token.

**STEP3:** Update the SA_TOKEN in the ministry maintained spreadsheet of secrets.

#### Database

Under `ROOT/devops/openshift/database/`, all the database related template files are stored.
- `mongo-ha.yml`: HA Mongo State-full-state deployment config template.

### OpenShift Setup

We have created a setup of make helper commands, Now we can perform following steps to setup any namespace.

- Setup your env variable in `ROOT/.env` file or in `ROOT/devops/Makefile`, sample env file is available under `ROOT/configs/env-example`. The list of essential env variables are

  1. NAMESPACE
  2. BUILD_NAMESPACE
  3. HOST_PREFIX (optional)
  4. BUILD_REF (optional, git brach/tag to use for building images)
  5. BUILD_ID (optional, default is 1)

#### Initial Setup

- Login and select namespace

- Setup network, security policies [OpenShift network policies](https://docs.developer.gov.bc.ca/openshift-network-policies/#networkpolicy-structure), ClusterRole addition for image puller and github-action rolebinding : `make init-oc NAMESPACE=$namespace`

#### ClamAV setup

- Run Github action `ClamAV - Install/Upgrade/Remove` to create ClamAV server in openshift. 
  - <img width="312" alt="image" src="https://github.com/bcgov/SIMS/assets/62901416/b53ebb67-2937-49fc-9b52-192580b6b161">
  - Select the `Environment` to create the server.
  - Input the action either install/upgrade/uninstall. 
  - ClamAV Image Tag for the version of clam av server in the workflow and `Run workflow'.

#### Crunchy setup

- Run Github action `Crunchy DB - Install/Upgrade` to create Crunchy server in openshift. 
  - ![image](https://github.com/user-attachments/assets/05e81461-908f-4cc8-942b-163e13582e93)
  - Select the `Environment` to create the server.
  - Input the action `install`. 
  - `Run workflow'.
  - After the s3 secret `pgbackrest-s3` gets created in the Openshift, edit/replace the secret values with the actual values from the s3 object store for this environment.

#### SFTP Setup

- Add to the existing env variable in `ROOT/.env` file or in `ROOT/devops/Makefile`, sample env file is available under `ROOT/configs/env-example`. The list of essential env variables are

  1. INIT_ZONE_B_SFTP_SERVER=
  2. INIT_ZONE_B_SFTP_SERVER_PORT=
  3. INIT_ZONE_B_SFTP_USER_NAME=
  4. INIT_ZONE_B_SFTP_PRIVATE_KEY_PASSPHRASE=

- Add the private key for the zone B sftp server in the file `ROOT/devops/openshift/zone-b-private-key.cer`

- Setup Zone B SFTP secrets: `make init-zone-b-sftp-secret NAMESPACE=$namespace`

#### Secrets Setup

- Add the appropriate openshift secrets in the Github Secrets -> Environments.

- Run Github action `Env Setup - Deploy SIMS Secrets to Openshift` to create all the secrets in openshift. 
  - <img width="405" alt="image" src="https://github.com/bcgov/SIMS/assets/62901416/3954742d-83fb-409a-a273-2d9c65d706ad">
  - Select the `Environment` to create the secrets.
  - Input the tag as `Build Ref` in the workflow and `Run workflow'.

#### FORMIO Setup

##### Build and Deploy

- Create Mongo DB: Run Github action `Env Setup - Deploy HA Mongo in Openshift for Formio`. Select the volume limit for the PVC, if not given default 2Gi will be taken during installation.

![image](https://github.com/user-attachments/assets/2e0e1049-2626-4685-a5b7-cec6114c3a66)

Note: For a fresh install we may need to [Build Forms](#build-forms) in the tools namespace and then deploy, else for deploying into a new environment, where the build is already available [Deploy Forms](#deploy-forms) is enough.

###### Build Forms

- Run Github action `Env Setup - Build Forms Server` to build the formio(Forms server) in tools namespace of openshift. 
  - <img width="340" alt="image" src="https://github.com/bcgov/SIMS/assets/62901416/caa8283b-ccf7-4e2c-8010-27f98d326dd5">
  - The minimum version of the formio server to be deployed is `v2.5.3`. Please refer the formio tag url for any updates needed.
  - Input the tag as `Build Ref` in the workflow and `Run workflow'.

###### Deploy Forms

- Fetch the `mongo-url` secret from the `mongodb-ha-creds` created as part of the previous `oc-deploy-ha-mongo` make command and update the `GITHUB secrets` -> Environment -> MONGODB_URI

- Run Github action `Env Setup - Deploy Forms Server` to deploy the formio(Forms server) in tools namespace of openshift. 
  - <img width="364" alt="image" src="https://github.com/bcgov/SIMS/assets/62901416/7a45e05b-4154-4809-8ba8-0210880cf622">
  - Select the `Environment` to build, deploy the Forms server and its related secrets, service and routes.
  - The minimum version of the formio server to be deployed is `v2.5.3`. Please refer the formio tag url for any updates needed.
  - Input the tag as `Build Ref` in the workflow and `Run workflow'.

##### Formio Definition Deployment

- Fetch the secrets from the `{HOST-PREFIX}-forms` created as part of the previous Github action and update the `GITHUB secrets` -> Environment -> 
  - FORMIO_ROOT_EMAIL : FORMS_SA_USER_NAME
  - FORMIO_ROOT_PASSWORD : FORMS_SA_PASSWORD
  - FORMS_URL : FORMS_URL
  - FORMS_SECRET_NAME : {HOST-PREFIX}-forms

- Run Github action `Release - Deploy Form.io resources` to deploy the forms resources to the formio server. 
  - ![image](https://github.com/bcgov/SIMS/assets/62901416/70868806-56f2-4686-ba1d-f02042619f7e)
  - Select the `Environment` to build, deploy the Forms server and its related secrets, service and routes.
  - Input the tag as `Build Ref` in the workflow and `Run workflow'.

### Redis Setup
- Run Github action `Redis Cluster - Install/Upgrade` to create Redis-cluster in openshift. 
![image](https://github.com/user-attachments/assets/675a534e-f313-4530-9dc6-e494ac0ea551)
  - Select the `Environment` to create the server.
  - Input the action either install/upgrade. 
  - `Run workflow'.

### Deploy API, Web, Workers, Queue-consumers

- Run Github action `Release - Deploy` to deploy the API Web Workers Queue-consumers in the namespace. 
  - <img width="358" alt="image" src="https://github.com/bcgov/SIMS/assets/62901416/c7b18f0c-cdc9-4e23-92fe-edc88017c054">
  - Input the tag as `Git Ref` in the workflow.
  - Select the `Environment` to deploy the API Web Workers Queue-consumers.
  - `Run workflow'.

### Crunchy Backup and Restore
- Note Crunchy has automatic jobs to have backups running automaticatlly to restore to a particular timestamp, make file has been created for ease of execution.
- Run Github action `Crunchy DB - Install/Upgrade` to upgrade the crunchy helm chart in the openshift server. 
  - ![image](https://github.com/user-attachments/assets/07daceef-4e32-431a-a37a-9f79d91bd1c4)
  - Select the `Environment` to restore the crunchy.
  - Input the action either `upgrade`. 
  - Check the checkbox Enable restore.
  - Input the timestamp the DB has to be restored in 'YYYY-MM-DD HH:MM:SS' format.
  - `Run workflow'.
- To run the helm restore, the postgres operator has a security command to enable it from your local.
  - Connect the openshift server locally using the oc commands and the oc token.
  - Get proper approvals before the Restore command is executed.
  - Run the command `kubectl annotate -n <namespace> postgrescluster simsdb --overwrite postgres-operator.crunchydata.com/pgbackrest-restore="$(date)"` . Update the namespace with the approporiate environment namespace to start the restore.
- Disable Restore
  - Update the crunchy openshift with the restore disabled by running the helm upgrade github action `Crunchy DB - Install/Upgrade` again like below.
  - ![image](https://github.com/user-attachments/assets/9b5a31f2-d86c-4bf7-a804-8e3641ed04b4)
  - This disables the restore in helm chart, thus even when the helm restore command is run again locally from the previous steps, the restore will not happen.

### Postgres major version upgrade steps:

- Remove HPA and bring down the services: workers, queue-consumers, api, web and EDW api by making the pods to 0 for each of these services.
- [This is a one time operation only: Not to be run for every postgres major version upgrade] Before running the backup command in each of the environments, run the `Crunchy DB - Install/Upgrade` github action (WITHOUT RESTORE) to ensure that the s3 secret gets created in Openshift. 
- After the s3 secret `pgbackrest-s3` gets created in the Openshift, edit/replace the secret values with the actual values from the s3 object store for that environment.
- Take a full backup of the database in both PVC and s3 by running the below commands in the `simsdb-repo-host-0` pod terminal:

`pgbackrest --stanza=db backup --type=full --repo=1`

`pgbackrest --stanza=db backup --type=full --repo=2`

- Check if the backups are successfully taken by running the below command in the `simsdb-repo-host-0` pod terminal:
`pgbackrest info`

- Take a full local backup of the database.

- Upgrade the database using the github action `Crunchy DB - Postgres Version Upgrade`

The above workflow is responsible for the following:

1. running the postgres-upgrade resource via helm upgrade --install to initiate the postgres version upgrade
2. annotating the cluster for the upgrade
3. patching the cluster to allow it to shutdown for the upgrade
4. removing the annotation after the upgrade completes successfully
5. starting the cluster back with the upgraded postgres version

- Once the workflow completes, wait for all the pods to be up and running, then check the postgres version:
`oc exec -it << postgres cluster pod name >> -n << NAMESPACE >> -- psql -c "SELECT version();"`

- Deploy the application again.

- Once the upgrade is complete, do the following: 
* remove the completed `pgupgrade` jobs from the openshift console (if any).
* update the `values-{{namespace}}.yaml` and the `values.yaml` resource files and create a pull request to have the latest upgraded postgres version. This ensures that when the next time `helm upgrade` is called, it has the most updated postgres version. 


- Post-Upgrade Tasks

1. Run the following in the master pod of the postgres cluster to regenerate statistics (used by the query planner for optimization) for the upgraded postgres version:

`vacuumdb --all --analyze-in-stages`

<img width="717" alt="image" src="https://github.com/user-attachments/assets/50144625-45b3-43de-82c0-655372fb3b98" />

[Steps 2 and 3 below are NOT to be performed immediately during the upgrade process.]

2. [To be done later after data integrity verification in the upgraded postgres version, NOT REQUIRED TO BE DONE DURING THE UPGRADE PROCESS] After the upgrade is successful and thoroughly checked by connecting to the database, checking the version and checking the data, run the following in the master pod to delete the old cluster:

`sh /pgdata/delete_old_cluster.sh`

3. [To be done later after data integrity verification in the upgraded postgres version, NOT REQUIRED TO BE DONE DURING THE UPGRADE PROCESS] To delete the WAL (Write-Ahead Logging) files from the previous postgres version, run the following:

`rm -rf /pgdata/pg15_wal`

4. To upgrade the pgaudit extension, run the following in the master pod of the postgres cluster:

`cd pgdata`

`vi /pgdata/update_extensions.sql`

In the editor, update and save the file as following:

```
\connect template1
DROP EXTENSION pgaudit;
CREATE EXTENSION pgaudit;
\connect postgres
DROP EXTENSION pgaudit;
CREATE EXTENSION pgaudit;
\connect simsdb
DROP EXTENSION pgaudit;
CREATE EXTENSION pgaudit;
```

Save the file and exit the editor.

Execute the above updated file:

`psql -f /pgdata/update_extensions.sql`

<img width="1919" alt="image" src="https://github.com/user-attachments/assets/8c4af58e-91a1-4fca-8537-94927da6f2b0" />

Once this executes successfully, the postgres upgrade is complete.

- Deploy the application again to restart all the services.

- **[To be executed ONLY if the backup cron jobs for full and incremental backups fail after the postgres version upgrade]** 

`pgbackrest stanza upgrade` needs to be updated after the postgres major version upgrade in case the full and incremental backups jobs fail:

Get the name of the master pod:

`oc get pods -n << namespace >> -l postgres-operator.crunchydata.com/role=master -o jsonpath='{.items[0].metadata.name}'`

Perform the stanza upgrade:

`oc exec -n << namespace >> << pod name >> -c database -- pgbackrest stop --stanza=db`

`oc exec -n << namespace >> << pod name >> -c database -- bash -c "rm -f /tmp/pgbackrest/db.stop"`

`oc exec -n << namespace >> << pod name >> -c database -- pgbackrest stanza-upgrade --stanza=db --log-level-console=info`

Check the status of the stanza upgrade after the upgrade completes:

`oc exec -n << namespace >> << pod name >> -c database -- pgbackrest check --stanza=db --log-level-console=info`

A successful stanza upgrade will give a successful log message similar to below:

<img width="1098" alt="image" src="https://github.com/user-attachments/assets/a7255a9e-03e6-4fa1-a6ae-ba0ba1e4ef96" />

The above will update the stanza to be compatible with the upgraded postgres version, allowing for backup jobs to execute properly.

- **[To be executed ONLY in case of database corruption]** Steps for the restore using the PVCs in case of any issues with the upgrade, run the following commands:

Remove HPA and bring down the services: workers, queue-consumers, api and the web by making the pods to 0 for each of these services.

Run the github action with the restore enabled and provide the restore target and the restore repo.

After the restore operation is successful, run the below command to set the restore to false.

`make upgrade NAMESPACE=<< NAMESPACE >> RESTORE_ENABLED=false`

### Crunchy `read-only-user` setup
**Steps to Perform in Master Node of Postgres**
1. Wait around 20 mins to deploy helm chart completely after Helm upgrade.
2. Run `connect-[ENV]-db-superuser` for each environment from `~/sources/makefile`  eg. `make connect-dev-db-superuser MASTER_POD=Pod_id`
3. For superuser credentials please look into openshift secrets. Secret name: simsdb-pguser-postgres Secret key names: `user` and `password`.
4. Once connected to Database as superuser, run the following commands.

```
GRANT USAGE ON SCHEMA information_schema TO "read-only-user";
GRANT USAGE ON SCHEMA sims TO "read-only-user";
GRANT SELECT ON ALL TABLES IN SCHEMA sims TO "read-only-user";
ALTER DEFAULT PRIVILEGES IN SCHEMA sims GRANT SELECT ON TABLES TO "read-only-user";
```
    _Finding Master Pod: Review logs of db pods and they will declare as leader or state that they are following the leader._

## Troubleshooting and Additional Context

### Some Additional Commands

- Delete the resources associate with Mongo database (PVCs are not deleted): `oc-db-backup-delete-mongodb`

### Redis cluster failing to recover

#### Partial cluster failure recovery

When redis cluster is restarted or pods are put down and started, and the cluster did not recover gracefully in the openshift environment, or when the Redis node does not connect to another node and join the cluster.

Please run the below command in the redis terminal in one of the pods, to find if the nodes are failing.
```
CLUSTER NODES
```

 - Run the following Github action `Env Setup - Redis recovery in Openshift` - Check if the masters are Cluster meet successfully.


#### Total cluster failure recovery
##### When nothing above works - Important this is the last resort, we will not have any backups of db, but one good thing is it will not clear the PVCs, so when reinstalled, the PVCs are reused and no loss of data is expected.
The redis nodes are unable to connect the cluster we have to delete and deploy the redis instances and create cluster again to make redis up and running normally. 

Follow the given set of instructions to deploy the redis instance and create cluster.

 - STEP 1: Delete the redis-cluster using the Helm uninstall in the helm openshift console.

 - STEP 2: Follow the instructions from the section above [Redis Setup](#redis-setup) to setup redis.

 - STEP 3: Restart queue-consumers and api. 

 - STEP 4: If this activity is performed in DEV(!!ONLY DEV ENVIRONMENT!!) environment, please pause the schedulers used for file integrations. 

### Pod disruption budget and Pod replicas
- All pods are created with 2 replicas and will go to a maximum of 10 replicas when load increases.
- Pod disruption budget is set for all the deployment config pods (except the db backup container) with a maxUnavailable value of 1.
- For the databases mongo has a maxUnavailable value of 1, but redis has a maxUnavailable of 2.
- As per the configuration, when there is a drain of nodes or maintenance happening, only one node will be drained and the application will be live.
- Sample PDB for our API is shown below:
<img width="995" alt="image" src="https://github.com/bcgov/SIMS/assets/62901416/41807046-5123-4bbe-a896-e1dfbe19ea4e">
