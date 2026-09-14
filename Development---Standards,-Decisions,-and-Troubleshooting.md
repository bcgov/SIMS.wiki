This page is intended to define decisions about code, patterns and whatever else that represents what the Teams must try their best to follow.

## Development Environment Setup

### Setup for DevOps

To view the DevOps documentation, [go here](https://github.com/bcgov/SIMS/wiki/DevOps-and-Running-the-Application#devops).

* OpenShift
* Keyclock
* Docker (local development setup - you will need to include node.js & npm)
* Make/Test CMD

### Plugins to be installed
* [Volar](https://marketplace.visualstudio.com/items?itemName=Vue.volar)
* [TypeScript Vue Plugin (Volar)](https://marketplace.visualstudio.com/items?itemName=Vue.vscode-typescript-vue-plugin)
* [ESLint](https://marketplace.visualstudio.com/items?itemName=dbaeumer.vscode-eslint)
* [Prettier - Code formatter](https://marketplace.visualstudio.com/items?itemName=esbenp.prettier-vscode)
* [Code Spell Checker](https://marketplace.visualstudio.com/items?itemName=streetsidesoftware.code-spell-checker) 
* [Better Comments](https://marketplace.visualstudio.com/items?itemName=aaron-bond.better-comments) (optional but recommended)
* [JavaScript Debugger (Nightly)](https://marketplace.visualstudio.com/items?itemName=ms-vscode.js-debug-nightly)
* [SQL Formatter](https://marketplace.visualstudio.com/items?itemName=adpyke.vscode-sql-formatter)
* [YAML](https://marketplace.visualstudio.com/items?itemName=redhat.vscode-yaml) - Plugin to format YAML files
* [Jest](https://marketplace.visualstudio.com/items?itemName=Orta.vscode-jest)

### VS Code settings to use LF for end of line as default

- Create a new file in VS code and check the format. It must be LF as shown here. 

![image](https://user-images.githubusercontent.com/54600590/161621144-74c25e0e-ed4f-43c1-8faf-f6f240f32823.png)

If otherwise please make sure your VS code file editor settings are configured to use LF.
![image](https://user-images.githubusercontent.com/54600590/161621625-4f1e104c-d7bf-4457-af5a-24bfec8a09c0.png)

### GIT settings to avoid LF being replaced by CRLF during commit

- Check for core.autocrlf settings in GIT.
Run the following command and it must return false.
`git config --get core.autocrlf`


_If the above command returns true, please run the following command_

`git config --local core.autocrlf false`

Ref: https://stackoverflow.com/questions/1967370/git-replacing-lf-with-crlf

Now validate again with `git config --get core.autocrlf` to ensure your command ran successfully. The command must return false.

### How to debug the API

The GitHub repository contains the VS Code `launch.json` that will enable the debug option as shown below.

![image](https://user-images.githubusercontent.com/61259237/217410487-8ff887c9-3250-4907-a163-77f146b1ce33.png)

#### Debugging

1. Start the API using `npm run start:debug`. This command is not executing the migrations. If needed the migrations can be executed also using `npm run setub:db`.
2. Navigate to VSCode debug menu and attach the debug to the process.

![image](https://user-images.githubusercontent.com/61259237/163241192-01f252c6-2037-428e-8423-ac4b12d6917c.png)

### Coding typescript

### Sample class example
```typescript
/**
 * This is my const.
 */
const THIS_IS_A_CONST = 123456;

/**
 * My comment with a proper sentence that starts usually with a
 * capital letter and finishes with a period.
 * Try to add comments that make it better to understand the
 * business logic does not only describes the method itself.
 */
export class MyClassWithACRONYM {
  /**
   * My private local variable.
   */
  private myLocalVariable = 123;

  constructor(private readonly myVariable: string) {
    // Do something
  }

  /**
   * Try to give a comment that provides some business context instead
   * of only describing what we can read from the code itself.
   * For instance, for the below 'if' condition, instead of saying
   * 'If THIS_IS_A_CONST is equal to myNumber then do something we can explain why
   * do we need to check it from a business perspective.
   * @param myNumber my number that we need for this and that,
   * @param myOptionalParameter used in the case A and B when X is needed.
   */
  async myPublicMethod(
    myNumber: number,
    myOptionalParameter?: string
  ): Promise<number> {
    if (myNumber === THIS_IS_A_CONST) {
      // Use early return when possible to reduce code complexity.
      return this.myAsyncMethodCallA(myOptionalParameter);
    }

    return this.myAsyncMethodCallB(this.myVariable);
  }

  /**
   * Add nice comments as described before.
   */
  private myPrivateMethod() {
    // Do something.
  }
}
```

#### How to declare an enum
```typescript
/**
 * Enumeration types for Notes.
 */
export enum NoteType {
  /**
   * Note type general.
   */
  General = "General",
  /**
   * Note type Restriction.
   */
  Restriction = "Restriction",
  /**
   * Note type System.
   */
  System = "System actions",
  /**
   * Note type Program.
   */
  Program = "Program",
}
```

### TypeORM
#### Entities

```typescript
/**
 * Entity for notes.
 */
@Entity({ name: TableNames.Notes })
export class Note extends RecordDataModel {
  @PrimaryGeneratedColumn()
  id: number;
  /**
   * Note type.
   */
  @Column({
    name: "note_type",
    type: "enum",
    nullable: false,
  })
  noteType: NoteType;
  /**
   * Description of the note.
   */
  @Column({
    name: "description",
    nullable: false,
  })
  description: string;
/**
   * Total income value retrieved from CRA file
   * (currently line 15000 form tax file).
   */
  @Column({
    name: "cra_reported_income",
    nullable: true,
  })
  craReportedIncome?: number;
}
```

Where default options are used, the option should be omitted:

**Bad**
```
  /**
   * Institution user that submitted the offering.
   */
  @ManyToOne(() => User, { eager: false, cascade: false, nullable: false })
  @JoinColumn({
    name: "submitted_by",
    referencedColumnName: "id",
  })
  submittedBy: User;
```
**Good**
```
  /**
   * Institution user that submitted the offering.
   */
  @ManyToOne(() => User, { nullable: false })
  @JoinColumn({
    name: "submitted_by",
    referencedColumnName: "id",
  })
  submittedBy: User;
```

#### Find Options
Find methods should follow standard SQL layout. I.e.
```
userRepository.find({
    select: {},
    relations: {},
    where: {},
    order: {},
    skip: 5,
    take: 10,
    cache: true,
})
```

See https://typeorm.io/docs/working-with-entity-manager/find-options.

#### History Tables
History tables are a mirror of the business table with the following changes:
* Columns history_timestamp and history_operation should be default columns for all the history tables.
* Columns other than the above-mentioned should reflect the columns from the original table without constraints and relationships.
* The order of the columns below follow the exact same order from the existing table.

### Controllers

The dynamic router can conflict with its similar pattern static router, for eg: @Get("programs") can conflict with @Get(":id"), so when creating a dynamic router controller, make sure the similar pattern static controller is at the top and dynamic controller are at the bottom.

ref: https://stackoverflow.com/questions/58707933/node-js-express-route-conflict-issue ,
https://poopcode.com/how-to-resolve-parameterized-route-conficts-in-express-js/
![image](https://user-images.githubusercontent.com/77353155/181094814-e10215d0-22d9-4cf9-978b-7b68cf650709.png)

### Controller DTO Models

* DTOs are placed on files with the suffix `dto.ts`;
* DTOs received by the API are named `MyClassAPIInDTO` where `APIInDTO` states that this is a DTO that serves as API input;
* DTOs returned by the API are named `MyClassAPIOutDTO` where `APIOutDTO` states that this is a DTO that is returning data from the API;
* The DTO names should be kept the same when mapped on the client application;
* All data returned from the API should be mapped to a DTO and then returned. Do not expose data in the API directly from _Business Services Layer_ or _Repository Layer_;
* All DTOs must be defined as classes to allow the Swagger documentation to be generated with the automatically out-of-box features as much as possible;
* All DTOs received from the API should have [class validators](https://github.com/typestack/class-validator) associated with its properties. The only exception is when a _form.io Dry Run_ is performed.

**Sample Input DTO**
```typescript
export class MySampleClassAPIInDTO {
  @IsPositive()
  id: number;
  @IsDate()
  myPropertyOne: Date;
  @IsOptional()
  myPropertyTwo: string;
  @ArrayMinSize(1)
  @ValidateNested({ each: true })
  @Type(() => MyNestedObject)
  someArray: MyNestedObject[];
}
```

**Sample Output DTO**
```typescript
export class MySampleClassAPIOutDTO {
  id: number;
  myPropertyOne: Date;
  myPropertyTwo: string;
}
```

### Controller API Naming Convention
The naming of controller APIs should be in line with the pattern of tag definition in swagger.

Swagger Tag
resource-subresource

URN
resource/subresource/{pathParameter}/{subresource}

E.g
Swagger Tag
students-assessment

URN
/students/assessment/{assessmentId}/noa
/students/assessment/{assessmentId}/award

1. Resources should always be collections (except abbreviations like aest) and not singletons as seen in the example above.
2. Resources and subresources should always be in lowercase.
3. Complex resource or subresource names should be separated with a hyphen character.
4. Path parameters should always be camelcase e.g `assessmentId`.

### Error Handling

Try to have the exception typed with unknown. More information on [unknown on catch Clause Bindings](https://www.typescriptlang.org/docs/handbook/release-notes/typescript-4-0.html#unknown-on-catch-clause-bindings)

```typescript
try {
  // Do something that can throw an exception.
} catch (error: unknown) {
  if (error instanceof ApiProcessError) {
    // Do something with the typed object.
    if (error.errorType === SOME_SPECIFIC_ERROR) {
      // For instance, process the specific error.
    }
    return;
  }
  // Do something else.
}
```
#### Add a `cause` when appropriate:
When catching an error and throwing a higher lever error, add a cause. This way the line where the origin was thrown will be logged as well.
```typescript
    try {
      // Do something...
    } catch (error: unknown) {
      throw new Error(
        "Error while doing xyz.",
        { cause: error },
      );
    }
```

## Adding client root
* When calling an API from the vue, to add the client root, call `addClientRoot`, as shown below.

![image](https://user-images.githubusercontent.com/77353155/155813359-0152bb1b-b12b-4b86-ab82-1c523f3cb034.png)

If the client type is `aest`, then the `addClientRoot` will translate the URL as `api/aest/supporting-user/application/${applicationId}`

## PR review

### General
- Before raising the PR, review technical and business ACs.
- PR title must follow the pattern "#<Ticket_number> - Nice Description (#<PR Number>)".
- Add appropriate labels that also indicate the applications being impacted by the PR, for instance, `SIMS Api` or `Queue-Consumers`.
- Connect the issue using the button "Connect Issue", if not available install the Chrome Extension [ZenHub for GitHub](https://chrome.google.com/webstore/detail/zenhub-for-github/ogcgkffhplmphkaahpmffcafajaocjbd) or similar.
- If you are the author of the PR avoid resolving the comments, instead reply to them to let the reviewer be aware of your thoughts.
- If you are a reviewer try to mark the comments as resolved to help the PR author to identify easily what is still missing.
- Comments and conversations on the PR are good to let everyone be aware of what is happening but a quick call can also save a lot of time.
- Even if the ticket demands too many file changes, try to create small PRs to make it easier for reviewers to understand the changes. It also makes the PR review quicker.
- Once a review is raised, two reviewers are expected to be assigned to provide feedback and approve it.
  - The developers should take turns associating themselves across the PR and trying to balance the workload.
  - Ideally, two developers should be associated with the PR within an hour after it was raised and posted in the DEV Teams chat. The commitment is not to have the review finalized within one hour, it is about having developers associated with the review.
  - The team, as it is right now, will have two main reviewers assigned.
  - The two reviewers group must contain at least one main reviewer plus one developer.
  - The main reviewers should do the review after the other reviewers provide the feedback. The idea is that the review level achieves a point where we have more main reviewers or a main reviewer is no longer needed.
  - The first reviewer should make the best effort to try to find a good moment to start in the next three business hours. It does not mean finishing it in three hours, just try to start providing some feedback. If multiple PRs are open at the same time the delays will be completely acceptable. The goal is to allow the PR owner to start working on possible modifications sooner rather than later.
  - It is the PR owner's responsibility to enforce that the PR will have the required number of reviews for approvals in the time window described in the previous topics.
- PRs are about code review (**not people review**).
- Delete the branch after the merge is done (after merging **do not reuse the branch**).
- PR review is considered work as much as coding is, and for the good progress of the sprint, everybody should collaborate.

### Migration Rollback Scripts
The rollback scripts must be tested prior to PR creation.
1. Navigate to the backend folder.
2. Execute the `npm run migration:revert` as many times as needed to test all migrations added on the current PR.
3. Execute the `npm run migration:run` to have all migration applied again.

### SQL Files
* Comments must be present for every column.

## UI/UX

### Responsiveness
Right now we are not targeting and testing the solutions (Student, Ministry, etc.) to be responsive at mobile level but we are committed to use as much as possible the out-of-box features available in the UI frameworks currently used. That means that we are not putting efforts towards mobile enablement other than what we are getting out-of-box by just using the modern UI frameworks.

### Components Guide Samples

![image](https://user-images.githubusercontent.com/61259237/172933453-1a2a1f60-ba6b-472d-a6ee-96273db93fa1.png)

![image](https://user-images.githubusercontent.com/61259237/172933606-4abddca4-d5e1-45d0-8341-9e7b49afd664.png)

![image](https://user-images.githubusercontent.com/61259237/172932089-42979c44-713b-46c5-b6b5-60a0a2209bd0.png)

## Camumda
### Using BPMNs and DMNs
* Download Camnuda modeler

```
https://camunda.com/download/modeler/
```
* Use Camelcase;
* Create PR with changed BPMNs and DMNs;
* Use this Git repo for the latest copy;
* Do not hardcode environment-specific data. Use Env variables for environment-specific data;

### DMN Outputs
* If you have a DMN with only a single output, the result of evaluating the DMN in camunda will be a boolean value (e.g. `true`).
* If you have a DMN with multiple outputs, the result will be an object containing all outputs, e.g. `{"isForProfie": false, "isMedicalSchool": true}`.

## Artifactory Info
* Artifactory Reference: https://github.com/BCDevOps/developer-experience/blob/master/apps/artifactory/DEVHUB-README.md#docker-images
* Example pull from artifactory 
```
docker pull artifacts.developer.gov.bc.ca/redhat-docker-remote/ubi8/nodejs-16:1
```
* Example pull from redhat 
```
docker pull registry.access.redhat.com/ubi8/nodejs-16:1
```
* Example to see repo's in artifactory 
```
curl -u username:password -X GET "https://artifacts.developer.gov.bc.ca/artifactory/api/repositories?type=remote" | jq -r '(["ARTIFACTORYKEY","SOURCEURL"] | (., map(length*"-"))), (.[] | [.key, .url]) | @tsv' | column -t
```
* Example to login to artifactory 
```
docker login -u <USER_NAME> -p <USER_PASSWORD> artifacts.developer.gov.bc.ca/<REPO_NAME>
```
## Update Artifactory Credentials

If the credentials to use the artifactory `artifacts.developer.gov.bc.ca` are updated, then the builds will fail to pull the docker images from the artifactory.

Executing the following steps will update the openshift secret to have the most updated credentials to connect the artifactory.

**STEP 1(Find the source)** Find the most updated docker config secret present in the tools namespace. This is the source to copy the credentials. 

![image](https://github.com/bcgov/SIMS/assets/54600590/19864095-6225-41b3-82e7-a0d90d35cc68)

**STEP 2(Update the referenced secret)**: Use the values from the secret found in STEP 1 and update the values in the secret `artifactory-secret-credential`
Note: `artifactory-secret-credential` is the secret used by our build yml to connect artifactory. 

To update the values in the secret use Edit Secret option.

![image](https://github.com/bcgov/SIMS/assets/54600590/d7f65c44-2202-43fe-b288-e27798245c3e)

**Please be careful NOT to update the source secret from where the credentials were copied from**
# Backend
## Code to enhance SFTPIntegrationBase to search file names recursively(Use only when there is a requirement)

```ts
async getResponseFilesFullPath(
    remoteDownloadFolder: string,
    fileRegexSearch: RegExp,
    recursiveSearch = false,
  ): Promise<string[]> {
    let filesToProcess: Client.FileInfo[];
    const client = await this.getClient();
    try {
      if (recursiveSearch) {
        return await this.getFilePathsRecursively(
          client,
          remoteDownloadFolder,
          fileRegexSearch,
        );
      }
      filesToProcess = await client.list(remoteDownloadFolder, fileRegexSearch);
    } finally {
      await SshService.closeQuietly(client);
    }

    return filesToProcess
      .map((file) => path.join(remoteDownloadFolder, file.name))
      .sort();
  }

  private async getFilePathsRecursively(
    client: Client,
    remoteDownloadFolder: string,
    fileRegexSearch: RegExp,
  ) {
    const filePaths: string[] = [];
    const files = await client.list(remoteDownloadFolder);
    for (const file of files) {
      if (file.type === "d") {
        const subDirectoryFiles = await this.getFilePathsRecursively(
          client,
          path.join(remoteDownloadFolder, file.name),
          fileRegexSearch,
        );
        filePaths.push(...subDirectoryFiles);
      } else {
        console.log(path.join(remoteDownloadFolder, file.name));
        filePaths.push(path.join(remoteDownloadFolder, file.name));
      }
    }
    return filePaths.filter((filePath) =>
      fileRegexSearch.test(filePath.replace(/\\/g, "/")),
    );
  }
```
# Frontend
## Form.io
### Adding date pickers in Form-IO with a Text field component

**Step 1**: Drag and drop the given component into the form
![image](https://user-images.githubusercontent.com/54600590/196315840-70a8a4b9-586c-408a-b277-890f04017199.png)

**Step 2**: Select calendar picker from the widget options in the display tab
![image](https://user-images.githubusercontent.com/54600590/196316016-97110231-99d5-4052-bb87-f14564c5390b.png)
![image](https://user-images.githubusercontent.com/54600590/196316191-5329c1b7-1a94-47d0-b057-9cb244dcfa62.png)

**Step 3**: Use the following JSON for the widget settings.

```
{
  "type": "calendar",
  "allowInput": true,
  "clickOpens": true,
  "enableDate": true,
  "enableTime": false,
  "mode": "single",
  "noCalendar": false,
  "format": "yyyy-MM-dd",
  "dateFormat": "yyyy-MM-dd",
  "useLocaleSettings": false,
  "hourIncrement": 1,
  "minuteIncrement": 5,
  "time_24hr": false,
  "saveAs": "text",
  "locale": "en"
}
```
![image](https://user-images.githubusercontent.com/54600590/196316484-81a920ed-b456-4de7-bcc5-3c9ad4fe61fb.png)

### Adding Non constant hidden fields that are used in the calculated value in other fields to validate(`dryRun`)

- Ensure the hidden fields must be persistent when created.
![image](https://github.com/user-attachments/assets/44ebcf41-5af9-44bb-83e4-d06774596d33)
- Example shown below mention that the studyStartDate which is used in the calculation of the field, has been mentioned above as persistent when created in the above step.
![image](https://github.com/user-attachments/assets/7140c792-9c4c-4b10-a0de-239e5a55512f)
- On the API side, ensure before doing the dryrun validation, fetch the hidden variable and reassign it again to have proper validation during dry run.

### Adding hidden fields with constant values for validation(`dryRun`)

When hidden fields have values that must be preserved or enforced during server validations(`dryRun`), please ensure the below.
- Ensure the hidden fields in added to the form before the input consuming its calculated value.
- `persistent` should be set to true only if the value needs to be persisted, otherwise setting it to `false` allows the validation to happen and present the unwanted value to be persisted to DB.
- `calculateServer` must be `true` to ensure the calculated value will be reevaluated on the server side preventing user manipulation.
- `calculateValue` should contain the main logic that will define the input value. See the below image for an example of a constant value that we must ensure will not be changed by malicious user input.
![image](https://github.com/user-attachments/assets/5e740372-c7f2-44f6-949a-da8d781fa140)

### Removing styling from Panels
When a Panel is being used as only a structural component (e.g. to encapsulate other components with a show/hide condition), the class `panel-border-none` can be applied to the panel so remove any styling.

<img width="775" height="270" alt="image" src="https://github.com/user-attachments/assets/3694ef01-2ab5-48f3-be26-9dd239d7851d" />

### Handle missing data grid values in read only
If you have a data grid that is populated from another data source (e.g. parents supplementary-data), populating the grid as a calculated value as follows can cause problems:
```
value = data.parents
```

Specifically, subsequent loads of the form (i.e. in read only mode) will overwrite the persisted dataGrid value with the calculated value. A simple workaround is as follows:
```
// Only initialize on a new form to avoid overwriting data on form load.
if (!value?.length) {
  value = data.parents;
}
```
### Handling lost components on save
If you're saving a form and components unrelated to the actual update are being removed, it's most likely due to duplicate keys. The assumption is that this was allowed in older version of Form.io but the current version is removing anything but the first component with a duplicate key. This is a good task for CoPilot to check the whole pile if you're seeing unexpected removals in the diff.

## Vue
### Component throws a Cannot access 'foo' before initialization
If your component throws an error like the following:
```
index-AVULEHHw.js:1 ReferenceError: Cannot access 'o' before initialization
    at a (index-AVULEHHw.js:2070:158930)
    at index-AVULEHHw.js:2070:159061
 ...
```
it may be due to a `watchEffect` that calls functions (or subsequently invoked functions) that are defined after it. Because `watchEffect` triggers  immediately it can't reference variables/functions that aren't defined yet. The fix is to move `watchEffect` to the end of the `setup()/script setup`.

### Conditionally rendering tabs
Tabs which are loaded from an array can be conditionally rendered as follows:

```
<v-tabs color="primary" stacked grow show-arrows="always">
  <v-tab
    v-for="item in items"
    v-show="item.show?.() ?? true"
    :text="item.label"
    :key="item.label"
    :to="item.command()"
    :prepend-icon="item.icon"
  />
</v-tabs>
```
where the tab items follow this pattern:

```
  {
	label: "Profile",
	icon: "fa:fas fa-address-book",
	command: () => ({
	  name: AESTRoutesConst.STUDENT_PROFILE,
	  params: { studentId: props.studentId },
	}),
  },
  {
	label: "Disability",
	icon: "fa:fas fa-universal-access",
	command: () => ({
	  name: AESTRoutesConst.STUDENT_DISABILITY_PROFILE,
	  params: { studentId: props.studentId },
	}),
	show: () =>
	  hasRole(Role.StudentEditDisabilityProfile) &&
	  studentDetails.value.disabilityStatus !==
		DisabilityStatus.NotRequested,
  },
```
Note, the default here is to show a tab if no show() method is defined but this can be changed as necessary. See `src\views\aest\student\StudentDetails.vue` for a working example. We use v-show instead of v-if to avoid issues where the highlighting of the active tab can be wrong during navigation or direct URL navigation.

# Data Migration
To start, open a Terminal in `source/packages/backend`.

**Note:** Migration scripts will be run on whatever DB is defined in `POSTGRES_DB=aest` in .env.

## List migrations
`npm run migration:list` - This will list the most recent 5 migrations in descending order.

## Create a new migration script
`npm run migration:create <path>` - This will create a new migration script under `source/packages/backend/apps/db-migrations/src/migrations/path` where path is a local file name. The path should be descriptive, e.g. AddUserEmailIndex

This is just a skeleton migration script that needs to be populated. You can just replace the up and down methods with the contents of an existing file and rename the fileName and path to match your run/rollback scripts. The run and rollback scripts should be located under the folder for the entity to which they are applied and should have a descriptive name. E.g.
 - User/Create-index-lowercase-email.sql
 - User/Rollback-create-index-lowercase-email.sql

**Note:** Make sure your code contains the import import `{ getSQLFileData } from "../utilities/sqlLoader"` not `{ getSQLFileData } from "@sims/utilities"` as the latter is incorrect and your migration script won't run.

## Run a migration
`npm run migration:run` - Run all migration scripts that haven't been applied yet.

## Rollback a migration
`npm run migration:revert` - Rollback the latest migration script that was run.

# Testing
## Overview
Automated testing is performed using the following frameworks:
* [Jest](https://jestjs.io/)
* [supertest](https://www.npmjs.com/package/supertest)

## Backend
### E2E
#### Test Execution
Entire app tests can be run using the Makefile at sources/tests:

* `make e2e-tests-api` - Run API E2E tests
* `make e2e-tests-workers` - Run Workers E2E tests
* `make e2e-tests-queue-consumers` - Run Queue Consumers E2E tests
* `make e2e-tests-workflow` - Run Workflow E2E Tests

Test folders, test suites or individual tests can be run using the Jest plugin:
<img width="847" height="668" alt="image" src="https://github.com/user-attachments/assets/7a010588-29b2-4e2c-88e4-e1ab7fce3c5d" />

Individual tests can be run in VSCode from the Run and Debug panel ((`Ctrl+Shift+D`) **(Deprecated)**
1. Open the test spec (e.g. sources\packages\backend\apps\api\src\route-controllers\assessment\_tests_\e2e\assessment.students.controller.getAssessmentHistorySummary.e2e-spec.ts)
2. Select `API - Current test file (All)`
3. Click the Start arrow
<img width="992" height="506" alt="image (24)" src="https://github.com/user-attachments/assets/e6490774-6c99-4766-9395-168c40267eb0" />
To run only a single test case, add .only() to your test, E.g.
`it.only('It does the test')`
**Warning:** Be sure not to commit your changes.

**Note:** In order to not impact your Dev database, make sure to update to the E2E DB in sources/.env.

I.e. 
`
POSTGRES_DB=aest_e2e_tests
#POSTGRES_DB=aest
`
#### Reset test data
There are custom Tasks available to reset and seed the data for E2E tests. These will only run if the DB name has 'tests' in it.
<img width="668" height="208" alt="image" src="https://github.com/user-attachments/assets/c4872ad7-d978-4ecc-bc63-32db2f122a92" />

#### Standards
* E2E testing is performed at the controller level as it allows for the most depth in test coverage (controller->service->repo->DB)
* If multiple controllers (e.g. aest/institution/students) utilize a common service, each controller should still have it's own endpoint test as we are also testing features like authentication/authorization which are specific to the controller.
* Use factory methods wherever possible to create entities for testing. It reduces duplicate code and makes the code future-proof against future DB changes
* Prefer `expect(foo).toEqual({})` to do object level comparisons instead of individual assertions
* To ensure compatibility with the Jest graphical test runner, test descriptions must:
  * Be a single line (no string concatenation)
  * Not contain any embedded single quotes

### Unit
* `make backend-unit-tests`

### Frontend
Frontend tests are pending.