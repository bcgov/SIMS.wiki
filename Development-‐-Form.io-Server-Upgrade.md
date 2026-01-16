The Form.io server should be upgraded frequently to avoid too many major version gaps.

## Select a Version

### Step 1
While upgrading it, the current enterprise version can be used as a reference. The version can be checked in the [Product Release Notes](https://form.io/release-notes/). On the page, note the version and release date of the most recent release. E.g.

<img width="272" height="426" alt="image" src="https://github.com/user-attachments/assets/eb3dfec3-5ec6-4c5b-a373-3f45b74e1183" />

### Step 2
Go to the [GitHub Release Notes](https://github.com/formio/enterprise-release/blob/master/API-Server-Change-Log.md) and find the matching Major/Minor release version with the most recent Patch. E.g.

<img width="413" height="601" alt="image" src="https://github.com/user-attachments/assets/7872b3ae-13f2-4160-82b5-033f1858aeff" />

Where:
* The `formio@X.Y.Z` entry (e.g. `formio@4.5.1`)  indicates the server version to be installed.
* The `@formio/js@X.Y.Z` entry (e.g. `@formio/js@5.2.1`) indicates the client library version.

Note: It is possible that the required server version is not tagged in GitHub. If that's the case, then the latest commit for the stable version should be used instead. The git commit history can be cross referenced with the release date to determine the relevant commit.

## Form.io Client Lib

The [formiojs](https://www.npmjs.com/package/formiojs) lib is used in the Web portal and should be updated using the `npm command`. In order to find the matching versions of the dependant libraries:
* @formio/bootstrap
* bootstrap
* bootstrap-icons
* @fortawesome/fontawesome-free

Check the package.json for the formiojs version being installed. E.g. for v5.2.1 go to [v5.2.1 source](https://github.com/formio/formio.js/tree/v5.2.1/package.son) and check the dependencies/devDependencies:

<img width="418" height="207" alt="image" src="https://github.com/user-attachments/assets/16f647c3-ae5c-4bd2-ba73-486793dd1261" />

<img width="396" height="154" alt="image" src="https://github.com/user-attachments/assets/b8257fd5-0a4d-4580-94fd-b51f30086f40" />

## Form.io Server

The form.io Server version is defined along the make files (DevOps and Sources) in the constant `FORMIO_SOURCE_REPO_TAG` and also in the GitHub actions as default value.

In a regular server version upgrade where no other dependencies need to be upgraded (e.g. node version), the version should be changed in the below places.
- make file in DevOps: https://github.com/bcgov/SIMS/blob/main/devops/Makefile
- make file in Sources: https://github.com/bcgov/SIMS/blob/main/sources/Makefile
- GitHub Action `Env Setup - Build Forms Server`: https://github.com/bcgov/SIMS/blob/main/.github/workflows/env-setup-build-forms-server.yml
- GitHub Action `Env Setup - Deploy Forms Server`: https://github.com/bcgov/SIMS/blob/main/.github/workflows/env-setup-deploy-forms-server.yml

Once the above places are changed, the `make forms` will rebuild the local server, and the `Env Setup - Build Forms Server` can be used to test the new build in Openshift.

### Node version
The node version used to run the Form.io server needs to be kept in sync with with the version defined in the Dockerfile for the server version. E.g. [v4.5.1 Dockerfile](https://github.com/formio/formio/blob/v4.5.1/Dockerfile). The version update should be applied to:
* https://github.com/bcgov/SIMS/blob/feature/%235458-formio-server-upgrade/sources/packages/forms/Dockerfile
* https://github.com/bcgov/SIMS/blob/feature/%235458-formio-server-upgrade/sources/packages/forms/Dockerfile.dev

Because there are some differences in the file structure/content, DO NOT copy the entire file. Just update the image version to match.

Be careful of the usage of LTS node versions in Form.io. While they are stable and supported, they underlying version will change over time (see [Node.js releases](https://nodejs.org/en/about/previous-releases). For this reason, we should use the numbered version associated with the LTS release at the time of the Form.uoi


