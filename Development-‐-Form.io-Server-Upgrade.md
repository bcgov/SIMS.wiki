Form.io server should be upgraded frequently to avoid too many major versions gap.
While upgrading it, the current enterprise version can be used as a reference. The version can be checked in the [form.io release notes](https://github.com/formio/enterprise-release/blob/master/API-Server-Change-Log.md) looking for the current match between `formiojs` (client lib) and the `formio` (server), as shown below.

![image](https://github.com/user-attachments/assets/ed3ee157-f0a0-4f16-8985-3f9377afd713)

## Form.io Client Lib

The [formiojs](https://www.npmjs.com/package/formiojs) lib is used in the Web portal and should be updated using the `npm command`.

## Form.io Server

The form.io Server version is defined along the make files (DevOps and Sources) in the constant `FORMIO_SOURCE_REPO_TAG` and also in the GitHub actions as default value.

In a regular server version upgrade where no other dependencies need to be upgraded (e.g. node version), the version should be changed in the below places.
- make file in DevOps: https://github.com/bcgov/SIMS/blob/main/devops/Makefile
- make file in Sources: https://github.com/bcgov/SIMS/blob/main/sources/Makefile
- GitHub Action `Env Setup - Build Forms Server`: https://github.com/bcgov/SIMS/blob/main/.github/workflows/env-setup-build-forms-server.yml
- GitHub Action `Env Setup - Deploy Forms Server`: https://github.com/bcgov/SIMS/blob/main/.github/workflows/env-setup-deploy-forms-server.yml

Once the above places are changed, the `make forms` will rebuild the local server, and the `Env Setup - Build Forms Server` can be used to test the new build in Openshift.


