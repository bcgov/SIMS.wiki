The release strategy follows the below workflow.

![image](https://github.com/bcgov/SIMS/assets/61259237/25602958-797d-46ef-83cf-9e99231131c0)

To edit the workflow, please go to [FigJam](https://www.figma.com/file/wlOEeHLUNLR88IEIlJnKcV/SIMS-Release-Strategy?type=whiteboard&node-id=0-1&t=Usv27onpN6ggqUvc-0) or contact the designer on the project.

## Versioning

We try to follow the semantic version for the first part of the version (e.g. v1.0.0) and we opened an exception for the way that the build is currently appended to the semantic version using the `-build_number`, for instance, v1.0.0**-149**.
So, in general, the `v1.0.0` follows the same stated on the https://semver.org, where:
1. MAJOR version when you make incompatible API changes.
2. MINOR version when you add functionality in a backward-compatible manner.
3. PATCH version when you make backward-compatible bug fixes.

## Branches

### main (permanent)

Contains all the history of the developed tickets and from where developers create new branches to work on tickets.
Developers must create pull requests once the work is done to have it merged into `main`. The pull requests are merged using the `Squash and merge` option. Every time that a pull request is merged it will generate a build with a tag, for instance, `main-123` and this will be automatically deployed to the DEV environment.

### release/hotfix (temporary)

Temporary branches created from `main branch`, prefixed with `release/` or `hotfix/` to allow the stabilization and manual tests to be executed and signed off by the business. They are intended to be short-lived. More than one release branch can exist at a given time, but it is not desirable.
The developers should create branches to work in any release/hotfix, last-minute change, or fix. Once the work is done, it should be merged into the release/hotfix branch through a pull request and using the `Squash and merge` option.
Once the release/hotfix is deployed it should be merged back to the `main branch` using the `Squash and merge` option. If any conflict happens the suggested approach is to create an intermediate branch for the conflict resolution and then merge it back to the `main`.

## Cherry picking

In the event that temporary branches (e.g. release/hotfix) are under development/stabilization and some feature/commit must be moved between them, the expectation is that a new branch should be created from the target branch and the git cherry-pick must be executed, to then allow a pull request to be created, reviewed and merged into the target branch using `Squash and merge`.

Step 1: Create a new branch from target branch where your cherry picked commit must go into. 
e.g. If you need to cherry-pick a commit from main branch into release branch, create a new branch from release branch.

Step 2: Go to VS Code IDE and find the commit to cherry-pick and right click on the commit and then execute the cherry pick. 
Click on source control on the left side and expand the branches accordion to find the commit.

To find commit and right click:

![image](https://github.com/bcgov/SIMS/assets/54600590/4886eafe-e54b-44fe-88e3-76550bb5d4c9)

To execute cherry-pick

![image](https://github.com/bcgov/SIMS/assets/54600590/c289dec9-ceec-490f-8b20-8d8aec4cc194)

![image](https://github.com/bcgov/SIMS/assets/54600590/5a1462a8-6258-4971-be9e-e769f4a70dfd)


Step 3: Once step 2 is done, the commit will become the part of new branch. So just push the commit to origin.



## How to start a release/hotfix

1. Decide which tag from the `main` branch will be used to create the release/hotfix.
2. Execute the GitHub action [Release - Create Branch](https://github.com/bcgov/SIMS/actions/workflows/release-create-branch.yml) to create the new branch.

![image](https://github.com/bcgov/SIMS/assets/61259237/361d0537-2ebc-4d28-b96f-875e8f4df033)

3. Execute the GutHub action [Release - Build All](https://github.com/bcgov/SIMS/actions/workflows/release-build-all.yml) to generate the tag and the release build. This may not be required if a hotfix PR will be merged into the hotfix branch, which will result in a build. 

![image](https://github.com/bcgov/SIMS/assets/77353155/f680cd7c-f498-4363-975f-3eea7d38339b)

4. Once the build is done, secrets can be deployed as needed to DEV/TEST/PROD if needed else skip to the next step (step 5).

![image](https://github.com/bcgov/SIMS/assets/77353155/85efa038-0e70-4da7-87ae-4faa8cb12e0a)

5. Once the build and secret deployment(only if needed) is done it can be deployed as needed to DEV/TEST/PROD.

![image](https://github.com/bcgov/SIMS/assets/77353155/1e49419c-41a8-48df-8407-b8f11f850903)

_Every new pull request merged into the release/hotfix branches will generate a new tag that can be deployed._

## How to create a release (release or hotfix)

To provide additional info about the release, we can create a new "Release" on GitHub to point to the release tag and add the tickets related to the release.

Once the version that will be deployed to TEST and other pre-prod environments is ready, we can create a new Release as below.

1. Navigate to the [Releases page](https://github.com/bcgov/SIMS/releases) and click on "Draft new release".
2. Search for the release tag, as shown below.
![image](https://github.com/bcgov/SIMS/assets/61259237/d450611c-a94a-4571-b16e-ae543e9a8ad0)
3. Generate the release content and publish it, as shown below (the release can be edited or deleted as many times as needed).
![image](https://github.com/bcgov/SIMS/assets/61259237/f717eefe-417f-47f8-99a2-e2092f260190)

### pre-release vs lastest release.
It should be set as "pre-release" till it reaches production.
Once it reaches production it should be set "latest" and have the "pre-release" unchecked.
#### Before Production
![image](https://github.com/user-attachments/assets/f3828e1c-7529-4119-8c6d-109d0e4ebd74)

#### Once deployed to production.
![image](https://github.com/user-attachments/assets/9d7040ed-2c3f-4f7c-b3b2-5764c72549a6)

### Adjusting the release for new changes on the release branch.

If the release branch receives more changes and needs to be deployed again, the release previously created can be changed to point to the new tag and also have its content updated to reflect the new ticket added.

## Merge a release/hotfix back to the main branch

Please find below an example of how to merge the release/hotfix back to the main branch. 
Assuming that there is no merge conflicts a PR can be created directly from the release/hotfix into main.
In case there are conflicts to be resolved, an intermediate branch can be create, as shown below.

1. Get the latest changes from the release/hotfix. For the below example we will be using `release/v1.0.0`.
```git
git checkout release/v1.0.0
git pull
```
2. Switch to the main branch, get the latest, and create a new branch to merge the release/hotfix.
```git
git checkout main
git pull
git checkout -b release-v1.0.0-to-main-merge
git merge release/v1.0.0
```
3. Resolve any merge conflicts
4. Request the approvals for the pull request.
5. Merge using the `Squash and merge` as mentioned also [release/hotfix section](#releasehotfix-temporary).
6. Delete the release/hotfix branch.

## Database Migrations

For every release applying DB migrations, a rollback plan will be needed. To know the exact differences between production and release versions, the below folders from both tags can be compared.

### GitHub URL with migrations. 

git diff --name-status v1.10.0-3362 v1.11.0-3526 | grep '^A' | awk '{print $2}' | grep '^sources/packages/backend/apps/db-migrations/src/migrations'| sed 's|.*/||'

https://github.com/bcgov/SIMS/tree/release_or_hotfix_tag/sources/packages/backend/apps/db-migrations/src/migrations

For instance, the comparison between the below versions will result in the below image, where the highlighted green area represents the files added between the two versions.

https://github.com/bcgov/SIMS/tree/v1.0.1-253/sources/packages/backend/apps/db-migrations/src/migrations
and
https://github.com/bcgov/SIMS/tree/v1.1.0-318/sources/packages/backend/apps/db-migrations/src/migrations


![image](https://github.com/bcgov/SIMS/assets/61259237/1ef5e01d-9f86-47af-b547-d2a4883e3104)

### DB Migrations Rollback

To execute the database rollback, please execute the GitHub Action [Release - Deploy DB Migrations REPL](https://github.com/bcgov/SIMS/actions/workflows/release-deploy-db-migrations-repl.yml) to create a temporary POD in the environment to allow DB migrations commands to be executed. Please provide the release version and environment, as shown below.

![image](https://github.com/user-attachments/assets/37f256de-19d1-4958-838c-1e6450a4333e)

A new POD named `[dev/test/stg]-db-migrations-repl-sims` will be created in Openshift.

Please use the POD terminal to interact with the REPL.
Once on terminal type: npm run migration:repl");
- Some available commands:
  - await get(DBMigrationsService).list()
  - await get(DBMigrationsService).run()
  - await get(DBMigrationsService).revert()
Use '.exit' to leave the REPL.

![image](https://github.com/user-attachments/assets/3c9e5c70-dd49-41cc-91b3-b5700c14b266)

_Note:_ only errors and warnings are logged. In case more details are needed, all logs can be enabled using the ENV variable `LOG_ALL` in the POD.

![image](https://github.com/user-attachments/assets/b46d6f17-1e0c-4dab-ae11-364e3037d04e)










