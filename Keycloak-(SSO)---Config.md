# Useful links

## Instances
- DEV
    - Master: https://dev.loginproxy.gov.bc.ca/auth/admin/master/console/#/realms/aestsims
    - Console: https://dev.loginproxy.gov.bc.ca/auth/admin/aestsims/console/#/realms/aestsims/users
- TEST
    - Master: https://test.loginproxy.gov.bc.ca/auth/admin/master/console/#/realms/aestsims
    - Console: https://test.loginproxy.gov.bc.ca/auth/admin/aestsims/console/#/realms/aestsims/users

## SSO Team
- Rocketchat: https://chat.developer.gov.bc.ca/channel/sso
- Wiki: https://github.com/bcgov/sso-keycloak/wiki
- BCeID - Common Hosted Single Sign-on (CSS): https://github.com/bcgov/sso-keycloak/wiki

# Configuring a Keycloak instance

## Getting access
1. Access the master instance with your IDIR account (SSO Team needed to provide access).
2. Configure the IDIR identity provider and give `realm administrator` access to your own user.
3. Access the console link to execute further configurations.

Reference: https://stackoverflow.developer.gov.bc.ca/questions/939/940

### Adding the IDIR identity provider.

![image](https://user-images.githubusercontent.com/61259237/214947937-74f2207f-b449-4150-8137-81e051f5f877.png)
- Alias: idir
- Display name: idir
- First login flow: first broker login
- Sync Mode: force
- Authorization URl: https://dev.loginproxy.gov.bc.ca/auth/realms/standard/protocol/openid-connect/auth?kc_idp_hint=idir
- Token URL: https://dev.loginproxy.gov.bc.ca/auth/realms/standard/protocol/openid-connect/token
- Logout URL: https://dev.loginproxy.gov.bc.ca/auth/realms/standard/protocol/openid-connect/logout
- User Info URL: https://dev.loginproxy.gov.bc.ca/auth/realms/standard/protocol/openid-connect/userinfo
- Client Authentication: Client secret sent as post
- Client ID: provided using the `Common Hosted Single Sign-on` portal (see below).
- Client Secret: provided using the `Common Hosted Single Sign-on` portal (see below).
- Validate Signatures: true
- Use JWKS URL: true
- JWKS URL: https://dev.loginproxy.gov.bc.ca/auth/realms/standard/protocol/openid-connect/certs

#### Where to find credentials (Client ID/Secret) for SiteMinder identity providers on Common Hosted Single Sign-on (CSS).

![image](https://user-images.githubusercontent.com/61259237/214982374-5b86cc38-305e-46e9-a32f-bd56a9d47c50.png)
