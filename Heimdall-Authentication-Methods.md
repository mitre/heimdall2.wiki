Heimdall supports multiple authentication methods, please references the [Authentication Methods](https://github.com/mitre/heimdall2/wiki/Environment-Variables-Configuration#authentication) in the [Environment Variables Configuration](https://github.com/mitre/heimdall2/wiki/Environment-Variables-Configuration) help page.

> [!WARNING]
> Heimdall only supports authentication using the authentication protocol `OIDC` (OpenID Connect). Currently `SAML` (Security Assertion Markup Language) is not supported.

# Local Authentication
Local authentication is the minimal and lowest level of authentication, it is accomplished via username password. Strong passwords are enforced.
Passwords are encrypted and stored on the application database (only applicable if deployed in server mode). 

> [!NOTE] 
> Password encryption is being changed to a FIPS compliant algorithm, for this reason current deployment of Heimdall that make use of Local Authentication must ensure that all users change their passwords during the transition period.

# External Authentication Only

Heimdall Server supports disabling local user logins via environment variables. This means only external authentication providers (such as OpenID Connect or LDAP) can be used to login to the server.

To use this feature set the following environment variables:
* `LOCAL_LOGIN_DISABLED=true`
* `ADMIN_USES_EXTERNAL_AUTH=true`
* `ADMIN_EMAIL=<Your admin's email address>`

Instead of the standard prompt, you will be given this message and the option to login with your configured authentication providers:
<div align="center">
<img width="558" alt="image" src="https://user-images.githubusercontent.com/66680985/153283335-11d9aa47-0096-4f4c-9d70-811a808d4d16.png"> 
</div>

## External Authentication Methods - Configuration
### LDAP
Review the necessary environment variables required for setting up:
* [LDAP Authentication](https://github.com/mitre/heimdall2/wiki/Environment-Variables-Configuration#ldap)
* [Google Authentication](https://github.com/mitre/heimdall2/wiki/Environment-Variables-Configuration#google)
* [GitHub Authentication](https://github.com/mitre/heimdall2/wiki/Environment-Variables-Configuration#github)
* [GitLab Authentication](https://github.com/mitre/heimdall2/wiki/Environment-Variables-Configuration#gitlab)
* [Okta Authentication (OpenID)](https://github.com/mitre/heimdall2/wiki/Environment-Variables-Configuration#okta)
* [Keycloak Authentication (OpenID)](https://github.com/mitre/heimdall2/wiki/Environment-Variables-Configuration#openid-connect)
* [Any Authentication Method that uses OpenID Protocol](https://github.com/mitre/heimdall2/wiki/Environment-Variables-Configuration#openid-connect)
## External Authentication Methods - Testing

### Testing Heimdall Server Integration with Okta

> [!NOTE]
> **This integration was tested without a network proxy and may not operate successfully behind a network proxy. Consider this when testing.**

_**Okta is an enterprise service which does not have open source testing servers. To test the Heimdall - Okta integration follow these steps:**_ 

**1.** Make a Dev account with Okta that provides a development Okta server. [Login or Sign Up Here](https://developer.okta.com/login/)

**2.** Make sure you login to the admin console of your Okta developer edition account. It should have a URL like `https://dev-39038161-admin.okta.com/admin/getting-started`.

**3.** Follow [these instructions from the Okta documentation](https://developer.okta.com/docs/guides/implement-oauth-for-okta/main/#create-an-oauth-2-0-app-in-okta) to create a Heimdall app integration. If you are doing development, this will likely be integrated with your local Heimdall build. Most importantly, the Client ID and Client Secret will be needed as environment variables in the Heimdall deployment and the callback will need to be set appropriately in the Okta integration.

> [!WARNING]
> **The Heimdall deployment needs to be SSL enabled, meaning an `https` build. One way to build Heimdall with https is to use the docker build.**
<details>
<summary>Example Screenshots of Okta integration for local Heimdall app build.</summary>
  <img width="1392" alt="Screenshot 2024-04-15 at 9 20 31 AM" src="https://github.com/mitre/heimdall2/assets/32680215/67a7a85f-08a8-4f53-8dfc-91510bc4d559">
  <img width="1392" alt="Screenshot 2024-04-15 at 9 20 40 AM" src="https://github.com/mitre/heimdall2/assets/32680215/5e08e064-5868-498b-840f-e4eb6d8b4367">
  <img width="1392" alt="Screenshot 2024-04-15 at 9 20 49 AM" src="https://github.com/mitre/heimdall2/assets/32680215/a36b334c-1491-480b-8d83-a8043133b7db">
</details>


**4.** Store the client id, client secret, external url, and Okta domain as env variables for Heimdall. Make sure the Okta domain is written without the `https://` because the code appends this on. Additionally, make sure the Okta domain is what the regular user would need to login rather than the admin domain used for updating the configuration. For example, the Okta domain should be set to something like `dev-39038161.okta.com`. 

<details>
<summary>Finding the Okta domain</summary>
This domain name can be found in the admin console under the user profile:
  <img width="318" alt="Screenshot 2024-04-15 at 10 32 48 AM" src="https://github.com/mitre/heimdall2/assets/32680215/bdc93cf0-2ebd-4736-9476-ca6263d8160c">
</details>

<details>
<summary>Example environment variables:</summary>
Most notably are the environment variables required for the Okta integration - `OKTA_DOMAIN`, `OKTA_CLIENTID`, `OKTA_CLIENTSECRET`, and `EXTERNAL_URL`. 

```
DATABASE_PASSWORD=********************************************************************
JWT_EXPIRE_TIME=1d
JWT_SECRET=********************************************************************
API_KEY_SECRET=********************************************************************
NGINX_HOST=localhost
OKTA_DOMAIN=dev-39038161.okta.com
OKTA_CLIENTID=0oagcmm1noUVRKMxo5d7
OKTA_CLIENTSECRET=********************************************************************
EXTERNAL_URL=https://localhost
```
</details>

**5.** Build Heimdall, for example, using the docker build to allow for https (http does not work with the Okta integration)

**6.** Create users in Okta and assign them to the Heimdall application. Users must have a username for it to work correctly.

<details>
<summary>Example Okta Users:</summary>
  <img width="1392" alt="Screenshot 2024-04-15 at 9 43 03 AM" src="https://github.com/mitre/heimdall2/assets/32680215/1a059584-7bae-4627-8aab-801ea9b4add1">
  <img width="1392" alt="Screenshot 2024-04-15 at 9 43 19 AM" src="https://github.com/mitre/heimdall2/assets/32680215/87371c76-e40a-42f1-8caf-a7d6c662bb16">
</details>