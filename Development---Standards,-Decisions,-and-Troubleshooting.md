This page is intended to define decisions about code, patterns and whatever else that represents what the Teams must try their best to follow.

## Development Environment Setup

### Setup for DevOps

To view the DevOps documentation, [go here](https://github.com/bcgov/SIMS/blob/main/docs/howto/devops.md).

* OpenShift
* Keyclock
* Docker (local development setup - you will need to include node.js & npm)
* Make/Test CMD

### Plugins to be installed
* [Vetur](https://marketplace.visualstudio.com/items?itemName=octref.vetur)
* [ESLint](https://marketplace.visualstudio.com/items?itemName=dbaeumer.vscode-eslint)
* [Prettier - Code formatter](https://marketplace.visualstudio.com/items?itemName=esbenp.prettier-vscode)
* [Code Spell Checker](https://marketplace.visualstudio.com/items?itemName=streetsidesoftware.code-spell-checker) 
* [Better Comments](https://marketplace.visualstudio.com/items?itemName=aaron-bond.better-comments) (optional but recommended)
* [JavaScript Debugger (Nightly)](https://marketplace.visualstudio.com/items?itemName=ms-vscode.js-debug-nightly)
* [SQL Formatter](https://marketplace.visualstudio.com/items?itemName=adpyke.vscode-sql-formatter)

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

#### Setting up for the first time

1. Navigate to the debug option on VS Code (item 1 in the image below).
2. Create a debug config using the settings button (item 2 in the image below).
3. Create a config like the one on item 3 in the image below using the below sample.
4. The configuration should be displayed on the option to debug (item 4 in the image below).

```json
{
  "version": "0.2.0",
  "configurations": [
    {
      "name": "Attach Nest JS",
      "request": "attach",
      "sourceMapPathOverrides": {
        "webpack:///./~/*": "${workspaceFolder}/sources/packages/backend/node_modules/*",
        "webpack://?:*/*": "${workspaceFolder}/sources/packages/backend/*"
      },
      "type": "node",
      "sourceMaps": true
    }
  ]
}
```

![image](https://user-images.githubusercontent.com/61259237/163240410-8525e357-414f-4d42-92eb-2d416119ee8a.png)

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

### Typeorm Database Models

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
### Controller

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
3. Complex resource or subresource names should be seperated with a hyphen character.
4. Path parameters should always be camelcase e.g assessmentId.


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

## Adding client root
* When calling an API from the vue, to add the client root, call `addClientRoot`
eg, 
![image](https://user-images.githubusercontent.com/77353155/155813359-0152bb1b-b12b-4b86-ab82-1c523f3cb034.png)

here if the client type is `aest`, then the `addClientRoot` will translate the URL as `api/aest/supporting-user/application/${applicationId}`


## PR review

### General
* PR title must follow the pattern "[web][api][openshift][SIMS #999] Nice Description"
* Connect the issue using the button "Connect Issue", if not available install the Chrome Extension [ZenHub for GitHub](https://chrome.google.com/webstore/detail/zenhub-for-github/ogcgkffhplmphkaahpmffcafajaocjbd) or similar.
* If you are the author of the PR avoid resolving the comments, instead reply to them to let the reviewer be aware of your thoughts.
* If you are a reviewer try to mark the comments as resolved to help the PR author to identify easily what is still missing.
* Comments and conversation on the PR are good to let everyone be aware of what is happening but a quick call can also save a lot of time.
* Once a review is raised, a reviewer should do the best effort to try to find a good moment to start in the next 3 business hours. It does not mean to finish it in the 3 hours, just to try to start providing some feedback. If multiple PRs are open at the same time the delays will be completely acceptable.
* PRs are about code review (**not people review**)
* **Squash the commits before merging to keep the main timeline clean.**
* Delete the branch after the merge is done (after merged **do not reuse the branch**).

![image](https://user-images.githubusercontent.com/61259237/158855135-7a7a6d25-88f5-44c0-9d92-4416dbfc6805.png)

### Migration Rollback Scripts
The rollback scripts must be tested prior to PR creation.
This could be done by connecting to the API container and executing the Typeorm migration commands.
1. Run the DB and the API using `make local-api`
2. Connect to API container using `make api`
3. Execute the Typeorm migration revert command `npx typeorm migration:revert` as many times as needed. The command will revert the last migration, so if there are more than one to be tested the command needed to executed multiple times.
4. Execute the Typeorm migration command `npx typeorm migration:run`

### SQL Files
* Comments must be present for every column.

## UI/UX

### Responsiveness
Right now we are not targeting and testing the solutions (Student, Ministry, etc.) to be responsive at mobile level but we are committed to use as much as possible the out-of-box features available in the UI frameworks currently used. That means that we are not putting efforts towards mobile enablement other than what we are getting out-of-box by just using the modern UI frameworks.

### Components Guide Samples

![image](https://user-images.githubusercontent.com/61259237/172933453-1a2a1f60-ba6b-472d-a6ee-96273db93fa1.png)

![image](https://user-images.githubusercontent.com/61259237/172933606-4abddca4-d5e1-45d0-8341-9e7b49afd664.png)

![image](https://user-images.githubusercontent.com/61259237/172932089-42979c44-713b-46c5-b6b5-60a0a2209bd0.png)

### DEV Sync up Meeting Topics
- Reorganize components folder structure
    - Suggest a new structure
    - Move models to types folder?
- DTOs Input/Output naming conventions
- Follow the typescript standards to eventually remove noImplicitAny, noImplicitThis and useUnknownInCatchVariables from tsconfig.json.
- Formio neeeds to use proper variable from vue editmode or createmode instead of ClientType

## Using BPMNs and DMNs
* Download Camnuda modeler

```
https://camunda.com/download/modeler/
```
* Use Camelcase;
* Create PR with changed BPMNs and DMNs;
* Use this Git repo for the latest copy;
* Do not hardcode environment-specific data. Use Env variables for environment-specific data;

### Deployment

* The Camunda Modeler can be used to deploy the workflow definitions to the DEV env. Other environments should be updated using the CI/CD;
* Provide a _Deployment Name_ that follows the `SIMS-<TicketNumber>-NiceDescription`, as shown in the image below;
* If during development multiple deployments were made, try to clean up the not necessary ones and leave only the most meaningful one, probably the last upload.

![image](https://user-images.githubusercontent.com/61259237/162821292-90646680-170a-46ae-989b-af63a8211c80.png)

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
## Adding date pickers in Form-IO with Text field component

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


# Troubleshooting

## Patroni

In case of problems with Patroni please refer to this link: https://github.com/bcgov/nr-get-token/wiki/Patroni-Troubleshooting






