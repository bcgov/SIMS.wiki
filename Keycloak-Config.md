# Useful links

## Instances
- DEV
    - Master: https://dev.loginproxy.gov.bc.ca/auth/admin/master/console
    - Console: https://dev.loginproxy.gov.bc.ca/auth/admin/aestsims/console
- TEST
    - Master: https://test.loginproxy.gov.bc.ca/auth/admin/master/console
    - Console: https://test.loginproxy.gov.bc.ca/auth/admin/aestsims/console
- PRO
    - Master: https://loginproxy.gov.bc.ca/auth/admin/master/console
    - Console: https://loginproxy.gov.bc.ca/auth/admin/aestsims/console

## SSO Team
- Rocketchat: https://chat.developer.gov.bc.ca/channel/sso
- Wiki: https://github.com/bcgov/sso-keycloak/wiki
- BCeID - Common Hosted Single Sign-on (CSS): https://bcgov.github.io/sso-requests
- Identity Provider Attributes: https://mvp.developer.gov.bc.ca/docs/default/component/css-docs/Identity-Provider-Attribute-Mapping/

## BSCS Integration
- https://stackoverflow.developer.gov.bc.ca/questions/512/515#515

# Configuring a Keycloak instance

## Getting access
1. Access the master instance with your IDIR account (SSO Team needed to provide access).
2. Configure the IDIR identity provider and give `realm administrator` access to your own user.
3. Access the console link to execute further configurations.

Reference: https://stackoverflow.developer.gov.bc.ca/questions/939/940

# Identity Providers

## IDIR

**This is the only IDP that must be configured while in the master instance.**

- Create a new identity provider as shown below.

![image](https://user-images.githubusercontent.com/61259237/214947937-74f2207f-b449-4150-8137-81e051f5f877.png)

- Set the below properties and leave the others with the default values, **setting [dev/test] accordingly to the environment**.
    - Alias: idir
    - Display name: idir
    - First login flow: first broker login
    - Sync Mode: force
    - Authorization URL: https://[dev/test].loginproxy.gov.bc.ca/auth/realms/standard/protocol/openid-connect/auth?kc_idp_hint=idir
    - Token URL: https://[dev/test].loginproxy.gov.bc.ca/auth/realms/standard/protocol/openid-connect/token
    - Logout URL: https://[dev/test].loginproxy.gov.bc.ca/auth/realms/standard/protocol/openid-connect/logout
    - User Info URL: https://[dev/test].loginproxy.gov.bc.ca/auth/realms/standard/protocol/openid-connect/userinfo
    - Client Authentication: Client secret sent as post
    - Client ID: provided using the `Common Hosted Single Sign-on` portal ([how to get client/secret](#where-to-find-credentials-client-idsecret)).
    - Client Secret: provided using the `Common Hosted Single Sign-on` portal ([how to get client/secret](#where-to-find-credentials-client-idsecret)).
    - Validate Signatures: true
    - Use JWKS URL: true
    - JWKS URL: https://[dev/test].loginproxy.gov.bc.ca/auth/realms/standard/protocol/openid-connect/certs
- Once the IDIR identity provider is configured, find the user and associate the `/Realm Administrator` role to it.
![image](https://user-images.githubusercontent.com/61259237/214992568-0b105ea6-ac45-48aa-8ce8-16d80be08f3b.png)
- The remaining configurations can be done using the console link.

#### Where to find credentials (Client ID/Secret)

Access the BCeID - [Common Hosted Single Sign-on (CSS)](https://bcgov.github.io/sso-requests) and look for the below information.

![image](https://user-images.githubusercontent.com/61259237/214982374-5b86cc38-305e-46e9-a32f-bd56a9d47c50.png)

### Configuring mappers

- identity_provider
    - name: identity_provider
    - Sync Mode: force,
    - Mapper Type: Attribute Importer
    - Claim: identity_provider
    - User Attribute Name: identityProvider

## BCeID (basic/business)

- Create a new identity provider as shown below.

![image](https://user-images.githubusercontent.com/61259237/214947937-74f2207f-b449-4150-8137-81e051f5f877.png)

- Set the below properties and leave the others with the default values. **As per team decision DEV/TEST is pointing to TEST**.
    - Alias: bceidboth
    - Display name: bceidboth
    - First login flow: first broker login
    - Sync Mode: force
    - Authorization URL: https://[dev/test].loginproxy.gov.bc.ca/auth/realms/standard/protocol/openid-connect/auth?kc_idp_hint=bceidboth
    - Token URL: https://[dev/test].loginproxy.gov.bc.ca/auth/realms/standard/protocol/openid-connect/token
    - Logout URL: https://[dev/test].loginproxy.gov.bc.ca/auth/realms/standard/protocol/openid-connect/logout
    - User Info URL: https://[dev/test].loginproxy.gov.bc.ca/auth/realms/standard/protocol/openid-connect/userinfo
    - Client Authentication: Client secret sent as post
    - Client ID: provided using the `Common Hosted Single Sign-on` portal ([how to get client/secret](#where-to-find-credentials-client-idsecret)).
    - Client Secret: provided using the `Common Hosted Single Sign-on` portal ([how to get client/secret](#where-to-find-credentials-client-idsecret)).
    - Validate Signatures: true
    - Use JWKS URL: true
    - JWKS URL: https://[dev/test].loginproxy.gov.bc.ca/auth/realms/standard/protocol/openid-connect/certs

### Configuring mappers

- identity_provider
    - name: identity_provider
    - Sync Mode: force,
    - Mapper Type: Attribute Importer
    - Claim: identity_provider
    - User Attribute Name: identity_provider
- bceid_username
    - name: bceid_username
    - Sync Mode: force,
    - Mapper Type: Attribute Importer
    - Claim: bceid_username
    - User Attribute Name: idp_user_name
- bceid_business_guid
    - name: bceid_business_guid
    - Sync Mode: force,
    - Mapper Type: Attribute Importer
    - Claim: bceid_business_guid
    - User Attribute Name: bceid_business_guid
- bceid_business_name
    - name: bceid_business_name
    - Sync Mode: force,
    - Mapper Type: Attribute Importer
    - Claim: bceid_business_name
    - User Attribute Name: bceid_business_name

## BCSC

- Create a new identity provider as shown below.

![image](https://user-images.githubusercontent.com/61259237/214995149-182e71c2-54f0-4a65-bc94-fcb2c6796970.png)

- Set the below properties and leave the others with the default values. **DEV/TEST is pointing to TEST**.
    - Alias: bcsc
    - Display name: bcsc
    - First login flow: first broker login
    - Sync Mode: force
    - Authorization URL: https://idtest.gov.bc.ca/login/oidc/authorize
    - Token URL: https://idtest.gov.bc.ca/oauth2/token
    - User Info URL: https://idtest.gov.bc.ca/oauth2/userinfo
    - Client Authentication: Client secret sent as post
    - Client ID: saved to "DeltaDocs" by "Tang, Jason AEST:EX"
    - Client Secret: saved to "DeltaDocs" by "Tang, Jason AEST:EX"
    - Issuer: https://idtest.gov.bc.ca/oauth2/
    - Default Scopes: openid profile email address
    - Validate Signatures: true
    - Use JWKS URL: true
    - JWKS URL: https://idtest.gov.bc.ca/oauth2/jwk

### Configuring mappers

- identity_provider
    - name: identity_provider
    - Sync Mode: force,
    - Mapper Type: Hardcoded Attribute
    - Claim: identity_provider
    - User Attribute Name: bcsc
- birthdate
    - name: birthdate
    - Sync Mode: force,
    - Mapper Type: Attribute Importer
    - Claim: birthdate
    - User Attribute Name: birthdate
- firstName
    - name: firstName
    - Sync Mode: force,
    - Mapper Type: Attribute Importer
    - Claim: given_names
    - User Attribute Name: firstName
    - Allow nullable property: [X]
- lastName
    - name: lastName
    - Sync Mode: force,
    - Mapper Type: Attribute Importer
    - Claim: family_name
    - User Attribute Name: lastName
    - Allow nullable property: [X]
- username
    - name: username
    - Sync Mode: force,
    - Mapper Type: Username Template Importer
    - Template: ${CLAIM.sub}@bcsc
- Country
    - name: Country
    - Sync Mode: force,
    - Mapper Type: Attribute Importer
    - Claim: address.country
    - User Attribute Name: country
- Locality (City/town)
    - name: Locality (City/town)
    - Sync Mode: force,
    - Mapper Type: Attribute Importer
    - Claim: address.locality
    - User Attribute Name: locality
- Street Address
    - name: Street Address
    - Sync Mode: force,
    - Mapper Type: Attribute Importer
    - Claim: address.street_address
    - User Attribute Name: street_address
- Region (State or Province)
    - name: Region (State or Province)
    - Sync Mode: force,
    - Mapper Type: Attribute Importer
    - Claim: address.region
    - User Attribute Name: region
- Postal Code
    - name: Postal Code
    - Sync Mode: force,
    - Mapper Type: Attribute Importer
    - Claim: address.postal_code
    - User Attribute Name: postal_code

# Client Scopes
- **address**
    - Settings
        - Name: address
        - Protocol: openid-connect
        - Type: Optional
    - Mappers
        - address
            - User Attribute Name for Street: street_address
            - User Attribute Name for Locality: locality
            - User Attribute Name for Region: region
            - User Attribute Name for Postal Code: postal_code
            - User Attribute Name for Country: country
            - User Attribute Name for Formatted Address: formatted
- **business-bceid**
    - Settings
        - Name: business-bceid
        - Protocol: openid-connect
        - Type: None
    - Mappers
        - BCeID Business Guid
            - Mapper Type: User Attribute
            - Name: BCeID Business Guid
            - User Attribute: bceid_business_guid
            - Token Claim Name: bceid_business_guid
- client-roles
    - Settings
        - Name: client-roles
        - Protocol: openid-connect
        - Type: None
    - Mappers
        - client-roles
            - Mapper Type: User Client Role
            - Name: client-roles
            - Token Claim Name: resource_access.${client_id}.roles
            - Add to ID Token: Off. **IMPORTANT!** Add to ID Token must be explicitly set to Off to minimize the size of the ID Token so it doesn't cause issues with SiteMinder logouts.
- default-name-scope
    - Settings
        - Name: default-name-scope
        - Protocol: openid-connect
        - Type: None
    - Mappers
        - lastName
            - Mapper Type: User Property
            - Name: lastName
            - Property: lastName
            - Token Claim Name: lastName
            - Claim JSON Type: String
        - givenNames
            - Name: givenNames
            - Property: firstName
            - Token Claim Name: givenNames
            - Claim JSON Type: String
- identity-provider
    - Settings
        - Name: identity-provider
        - Protocol: openid-connect
        - Type: None
    - Mappers
        - idpUsername
            - Mapper Type: User Attribute
            - Name: idpUsername
            - User Attribute: idp_user_name
            - Token Claim Name: idp_user_name
            - Claim JSON Type: String
        - Identity Provider
            - Mapper Type: User Attribute
            - Name: Identity Provider
            - User Attribute: identity_provider
            - Token Claim Name: identity_provider
            - Claim JSON Type: String
- load-test-gateway-audience-scope (**!!STRICTLY FOR DEV ENVIRONMENT ONLY!!**)
    - Settings
        - Name: load-test-gateway-audience-scope
        - Protocol: openid-connect
        - Type: None
    - Mappers
        - load-test-gateway
            - Mapper Type: Audience
            - Name: load-test-gateway
            - Included Custom Audience: load-test-gateway
- sims-api-audience-scope
    - Settings
        - Name: sims-api-audience-scope
        - Protocol: openid-connect
        - Type: None
    - Mappers
        - sims-api-audience
            - Mapper Type: Audience
            - Name: sims-api-audience
            - Included Custom Audience: sims-api
- username
    - Settings
        - Name: username
        - Protocol: openid-connect
        - Type: None
    - Mappers
        - userName
            - Mapper Type: User Property
            - Name: userName
            - Property: username
            - Token Claim Name: userName
            - Claim JSON Type: String

## Allowing mononymous names

By default, if the identity provider does not provide all information to create an account, the user will be redirected to a screen to provide the missing information. To allow users with mononymous names (where the first name is not present), we should disable this behavior, as shown below.

![image](https://user-images.githubusercontent.com/61259237/215205612-7f325edd-3fef-4960-9249-03282191b3d9.png)

# Clients

## Ministry (AEST)

- Create the client as below.

![image](https://user-images.githubusercontent.com/61259237/215000291-015e4552-8c6c-4ca3-907b-54be8fb1cd6c.png)

- Set the below properties
    - Access Type: public
    - Valid Redirect URIs:
        - https://[dev/test].sims.studentaidbc.ca/*
        - https://[dev/test]-aest-sims.apps.silver.devops.gov.bc.ca/*  (to be removed)
        - http://localhost:8080/* (do not add it for PROD)
    - Web Origins:
        - https://[dev/test].sims.studentaidbc.ca
        - https://[dev/test]-aest-sims.apps.silver.devops.gov.bc.ca (to be removed)
        - http://localhost:8080/* (do not add it for PROD)
    - Backchannel Logout Session Required: false
- Disable "Full Scope Allowed" as shown below.

![image](https://user-images.githubusercontent.com/61259237/215006082-1052c438-abf2-42d6-bd7a-af913edf91fa.png)

- Configure Client Scopes as shown below.

![image](https://user-images.githubusercontent.com/61259237/215212819-54e92c43-9ef9-4ac5-a5e7-92b77e25bedb.png)

### Groups configurations

The Ministry client is the only one currently using Keycloak groups and roles.
The list of groups and roles is kept in the internal Microsoft Teams files `General>Files>Analisys>SIMS Users Profiles and Access Permissions`.

The below mappers must be created to have "groups" presents on the token.

![image](https://user-images.githubusercontent.com/61259237/216729023-5e57f385-bf15-4976-b6c3-699257ae79e0.png)
![image](https://user-images.githubusercontent.com/61259237/216729104-141491e7-358c-44a4-8b06-7e6ad540c36b.png)

The roles must be created as shown below.

![image](https://user-images.githubusercontent.com/61259237/215225765-64716e37-4950-4245-9d8d-13e34e8f1a6d.png)

The groups must be created as below.

![image](https://user-images.githubusercontent.com/61259237/215225197-b23e6040-7d76-4969-9304-d9b94e38fa56.png)

For every group, the specific roles must be configured under the specific client, as shown below.

![image](https://user-images.githubusercontent.com/61259237/215225429-bbd7f903-edf0-48a7-835e-47f50aa53056.png)

#### Forms Roles Import

##### Generate the roles from DB

```sql
SELECT jsonb_pretty(
    json_build_object(
        'roles', json_build_object(
	        'client', json_build_object(
            'aest', (
                SELECT json_agg(row_to_json(t))
                FROM (
                    WITH auth_roles (auth_role, order_value) AS (
                        VALUES
                            ('view-form-submitted-data', 1),
                            ('view-form-history-list', 2),
                            ('view-decision-history', 3),
                            ('assess-item-decision', 4),
                            ('assess-final-decision', 5)
                    )
                    select distinct
                        CONCAT('forms.', dfc.authorization_key, '.', ar.auth_role) AS name,
                        CONCAT(dfc.form_category, ' role for ', dfc.authorization_key, ' authorization.') AS description
                    FROM
                        sims.dynamic_form_configurations dfc
                        CROSS JOIN auth_roles ar
                    WHERE
                        dfc.form_category IN ('Student appeal', 'Student form')
                    ORDER BY
                        name
                ) t
            )
           )
        )
    )::jsonb
);
```

##### Keycloak Partial Import

<img width="1102" height="569" alt="image" src="https://github.com/user-attachments/assets/446212c8-1c68-4031-b47c-6b2154791eee" />

1. Access Real Settings
2. Actions
3. Partial Import
4. Paste the JSON generated from the DB
5. Mark the roles as the items to be imported
6. Select "Skip" options to allow appending the new roles
7. Import

## Institution

- Create the client as below.

![image](https://user-images.githubusercontent.com/61259237/215003402-bf905778-6128-4565-a566-ac872ae4ccc5.png)

- Set the below properties
    - Access Type: public
    - Valid Redirect URIs:
        - https://[dev/test].sims.studentaidbc.ca/*
        - https://[dev/test]-aest-sims.apps.silver.devops.gov.bc.ca/*  (to be removed)
        - http://localhost:8080/* (do not add it for PROD)
    - Web Origins:
        - https://[dev/test].sims.studentaidbc.ca
        - https://[dev/test]-aest-sims.apps.silver.devops.gov.bc.ca (to be removed)
        - http://localhost:8080 (do not add it for PROD)
    - Backchannel Logout Session Required: false
- Configure Client Scopes as shown below.

![image](https://user-images.githubusercontent.com/61259237/215213695-61ebba8b-7319-49a2-b689-db86b2ddb7c3.png)

## Students

- Create the client as below.

![image](https://user-images.githubusercontent.com/61259237/215003666-8c5102be-48dd-43ae-8756-a59bbe24160d.png)

- Set the below properties
    - Access Type: public
    - Valid Redirect URIs:
        - https://[dev/test].sims.studentaidbc.ca/*
        - https://[dev/test]-aest-sims.apps.silver.devops.gov.bc.ca/*  (to be removed)
        - http://localhost:8080/* (do not add it for PROD)
    - Web Origins:
        - https://[dev/test].sims.studentaidbc.ca
        - https://[dev/test]-aest-sims.apps.silver.devops.gov.bc.ca (to be removed)
        - http://localhost:8080 (do not add it for PROD)
    - Backchannel Logout Session Required: false
- Configure Client Scopes as shown below.

![image](https://user-images.githubusercontent.com/61259237/215214219-afd29c96-81db-403c-810e-abcb820fe987.png)

## Supporting Users (Parent/Partners)

- Create the client as below.

![image](https://user-images.githubusercontent.com/61259237/215003804-827aeade-6a59-4bda-9ad1-7402fbc5fdff.png)

- Set the below properties
    - Access Type: public
    - Valid Redirect URIs:
        - https://[dev/test].sims.studentaidbc.ca/*
        - https://[dev/test]-aest-sims.apps.silver.devops.gov.bc.ca/*  (to be removed)
        - http://localhost:8080/* (do not add it for PROD)
    - Web Origins:
        - https://[dev/test].sims.studentaidbc.ca
        - https://[dev/test]-aest-sims.apps.silver.devops.gov.bc.ca (to be removed)
        - http://localhost:8080 (do not add it for PROD)
    - Backchannel Logout Session Required: false
- Configure Client Scopes as shown below.

![image](https://user-images.githubusercontent.com/61259237/215215072-ad6b93f5-d931-46a2-b935-42461b7e9ef7.png)

## Load test gateway (!!STRICTLY FOR DEV ENVIRONMENT ONLY!!)

- Create the client as below.

![image](https://github.com/bcgov/SIMS/assets/54600590/78aab97e-9945-491e-991f-c929f85640b6)

- Set the below properties
    - Access Type: confidential
    - Service Accounts Enabled: ON
    - Valid Redirect URIs:
        - https://[dev/test]-aest-sims.apps.silver.devops.gov.bc.ca/*
- Make sure in credentials tab the right client authenticator is selected
![image](https://github.com/bcgov/SIMS/assets/54600590/bbc1b547-a086-497c-95f7-7a7025bc6e07)

- Configure Client Scopes as shown below.

![image](https://github.com/bcgov/SIMS/assets/54600590/ecf1afb3-f688-4d73-b36a-ce00ae0e561d)

## Allowing duplicated user emails

Out-of-box Keycloak is configured to prevent two users to be created using the same email. If the second user is tried to be created and the same email is already associated with a different user, the below error will be displayed on the screen.

![image](https://github.com/bcgov/SIMS/assets/61259237/c25f9a3f-3e3c-48d5-aa49-e3f915083192)

For non-production environment tests users can share many times the same email. To allow the email duplication we need to explicitly have it configured as below.

![image](https://github.com/bcgov/SIMS/assets/61259237/ca1595be-7905-4020-8f0d-4cfbc6f12642)

## External API access (service accounts)

This section explains how to create a service account for external clients to access external SIMS API endpoints.
### Swagger API documentation
[Swagger DEV](https://dev.sims.studentaidbc.ca/external/swagger)

[Swagger TEST](https://dev.sims.studentaidbc.ca/external/swagger)

### Create an external parent client(For internal use only, must not be shared with external API consumers)
This client is created exclusively to define all the external client roles that will be assigned to service account user of external clients like `sdpr` and `atbc`. 
**Note:** The name(client id) of the external parent client must be strictly `external`.

**STEP1:** Click on create client 

<img width="751" height="252" alt="image" src="https://github.com/user-attachments/assets/833aafaf-1156-44ee-a36e-19ada4beeed6" />

**STEP2:** Provide the client setting details 

<img width="1453" height="619" alt="image" src="https://github.com/user-attachments/assets/ad9e7c59-26ac-4687-8129-97ed3e3191cd" />

<img width="1352" height="752" alt="image" src="https://github.com/user-attachments/assets/138bfe8d-1c86-4748-95ad-3c9d004bcecb" />

<img width="779" height="790" alt="image" src="https://github.com/user-attachments/assets/62a71931-b52a-40b1-9d39-d9b331adb196" />

### Create external client roles on parent client

**STEP1:** Navigate to client `external` and go to the roles tab. 

<img width="870" height="249" alt="image" src="https://github.com/user-attachments/assets/dafdc612-cadf-4f5c-943d-397ad2334820" />

**STEP 2:** Click on `Create role`, add role name(description optional) and save. 

<img width="578" height="199" alt="image" src="https://github.com/user-attachments/assets/e571be31-cf23-4975-8746-444c976675f6" />
<img width="671" height="409" alt="image" src="https://github.com/user-attachments/assets/3f4bf7ee-6e70-445e-9e92-9bf3f8252783" />
<img width="734" height="265" alt="image" src="https://github.com/user-attachments/assets/16a053a9-4522-47a5-9dba-4dc2cf52dd55" />


### Required client scopes for service account client(individual external client) creation.

Some specific client scopes are required for external service accounts. Please create them before creating any external service account.

#### Client scope: `external-azp-scope`

- Click on "Client scopes" and then on "Create client scope". Then fill in "Name" with "external-azp-scope".

![image](https://github.com/user-attachments/assets/fbee2c31-f593-420e-9295-7af4145cc332)

- Go to "Mappers" tab and click on "Configure a new mapper".;
- Select "Hardcoded claim" in "Mapper type". In "Name" type "external-azp-mapper", in "Token Claim Name" type "azp", in "Claim value" type "external" and click on "Save";

![image](https://github.com/user-attachments/assets/6d5bef9b-0baa-4c3f-8194-aa66451d7958)

#### Client scope: `sims-api-external-audience-scope`

- Click on "Client scopes" and then on "Create client scope". Then fill in "Name" with "sims-api-external-audience-scope".

![image](https://github.com/user-attachments/assets/9c72a001-a683-4574-a236-9247ef31e5b5)

- Go to "Mappers" tab and click on "Configure a new mapper";
- Select "Audience" in "Mapper type". In "Name" type "sims-api-external-audience", in "Included Custom Audience" type "sims-api-external" and click on "Save";

![image](https://github.com/user-attachments/assets/c70afa30-4070-438d-922d-32d22789d106)

### External service account client(external individual client) creation.
The external service account client is the client that is created to provide access to an external API consumer through service account credentials.

- On Keycloak, go to Clients and click on "Create client";
- Type the client ID and click on "Next";

![image](https://github.com/user-attachments/assets/921b9a9a-ed58-46b0-8603-e9915db18a1e)

- Turn "Client authentication" on, disable "Standard flow" and "Direct access grants", select "Service accounts roles" and click on "Next";

![image](https://github.com/user-attachments/assets/e391592b-db1b-41e7-ba05-360e290a6cb9)

- Click on "Save" button;

![image](https://github.com/user-attachments/assets/2ae47516-9547-40b5-8503-271b8530f7c2)

- Select the "Client scopes" tab, remove all client scopes but `<clientId>-dedicated` and click on "Add client scope" button;
- Select "sims-api-audience-scope", "sims-api-external-audience-scope", "external-azp-scope" and click on "Add" and select "Default";

![image](https://github.com/user-attachments/assets/397bb80e-13c9-4279-bf13-3114081a46b0)

- Select the client scope "client-roles" and click on "Add" and select "Default". This client scope "client-roles" is a built in default client scope and not a custom client scope.

<img width="905" height="473" alt="image" src="https://github.com/user-attachments/assets/5036c8fb-e0da-45fa-99ab-0bfe2c1d2168" />



- The credentials can be obtained from the "Credentials" tab. The client ID is the service account name and the secret can be copied form "Client Secret" field or regenerated by clicking on "Regenerate" button.

![image](https://github.com/user-attachments/assets/9a854792-0d44-4720-b82f-4172f25168dc)

### Assign external client role(s) to external service account client.

STEP1: Navigate to the service account client and click on tab `service account roles`

<img width="1000" height="266" alt="image" src="https://github.com/user-attachments/assets/b2a67e5a-cc3d-409f-9afe-b86ba4bd22be" />

STEP2: Click on `Assign role` and `Client roles`

<img width="618" height="347" alt="image" src="https://github.com/user-attachments/assets/34d7c961-d71f-4adb-bb04-3346deefc984" />

STEP3: Search and assign the role.

<img width="1149" height="429" alt="image" src="https://github.com/user-attachments/assets/ee22ed2a-f188-496c-8bd5-06a48c49f6f6" />

<img width="1056" height="340" alt="image" src="https://github.com/user-attachments/assets/fac9054b-cab0-473d-800c-63558cd09d81" />


### Testing / Troubleshooting

- Generate a token using the clientId/secret;

![image](https://github.com/user-attachments/assets/ff350017-1136-4158-a3f4-8e8ed5262ca1)

- Go to https://jwt.io and paste the access token. The attribute "aud" should contain "sims-api" and "sims-api-external". The attribute "azp" should have the value "external";

![image](https://github.com/user-attachments/assets/36a6e72a-1110-4e3f-8a1c-d07fefc6cb23)


