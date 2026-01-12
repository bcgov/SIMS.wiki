Form.io server should be upgraded frequently to avoid too many major versions gap.
While upgrading it, the current enterprise version can be used as a reference. The version can be checked in the [form.io release notes](https://github.com/formio/enterprise-release/blob/master/API-Server-Change-Log.md) looking for the current match between `formiojs` (client lib) and the `formio` (server), as shown below.

![image](https://github.com/user-attachments/assets/ed3ee157-f0a0-4f16-8985-3f9377afd713)

## Form.io Client Lib

The [formiojs](https://www.npmjs.com/package/formiojs) lib is used in the Web portal and should be updated using the `npm command`. [npm-check-updates](https://www.npmjs.com/package/npm-check-updates) can be used to check for the latest versions.

## Form.io Server

The form.io Server version is defined along the make files (DevOps and Sources) in the constant `FORMIO_SOURCE_REPO_TAG` and also in the GitHub actions as default value.

In a regular server version upgrade where no other dependencies need to be upgraded (e.g. node version), the version should be changed in the below places.
- make file in DevOps: https://github.com/bcgov/SIMS/blob/main/devops/Makefile
- make file in Sources: https://github.com/bcgov/SIMS/blob/main/sources/Makefile
- GitHub Action `Env Setup - Build Forms Server`: https://github.com/bcgov/SIMS/blob/main/.github/workflows/env-setup-build-forms-server.yml
- GitHub Action `Env Setup - Deploy Forms Server`: https://github.com/bcgov/SIMS/blob/main/.github/workflows/env-setup-deploy-forms-server.yml

Once the above places are changed, the `make forms` will rebuild the local server, and the `Env Setup - Build Forms Server` can be used to test the new build in Openshift.

### Node version
The node version used to run the Form.io server needs to be kept in sync with with the version defined in https://github.com/formio/formio/blob/main/Dockerfile. The version update should be applied to:
* https://github.com/bcgov/SIMS/blob/feature/%235458-formio-server-upgrade/sources/packages/forms/Dockerfile
* https://github.com/bcgov/SIMS/blob/feature/%235458-formio-server-upgrade/sources/packages/forms/Dockerfile.dev

Note: Because there are some differences in the file structure/content, DO NOT copy the entire file. Just update the image version to match.


