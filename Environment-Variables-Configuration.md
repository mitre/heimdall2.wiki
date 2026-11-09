## Configuration:

Nearly all settings are contained within a `.env` file.  If doing a local/development deployment, then this file should be in the `./apps/backend/`.  If doing a Docker production deployment, the file should be in the root directory for Heimdall (`.`).  Locally declared environment variables will take precedence over variables defined in the `.env` file. If any setting described below is not present in either the `.env` file or in local environment variables, then a default value will be used if applicable.

> [!TIP]
> Please see the `setup-dev-env.(sh/bat)` and `setup-docker-env.(sh/bat)` scripts use to build a partial `.env` basic configuration file.

> [!IMPORTANT] 
> The exceptions for settings that might not be within the `.env` file are for variables that affect the programming language runtime (ex. Node.js) directly.  In this case, you will need to export those variables directly yourself in the manner appropriate for your environment/operating system.

### External variables
 - `NODE_EXTRA_CA_CERTS`: A path to a certificates file.  "When set, the well known 'root' CAs (like VeriSign) will be extended with the extra certificates in file. The file should consist of one or more trusted certificates in PEM format." as per [Node.js's documentation](https://nodejs.org/api/cli.html#node_extra_ca_certsfile).  (No default, must be set if using non-well-known certificates such as self-signed certificates) 

    NOTE: The Docker Compose and Helm chart orchestration solutions have mechanisms to either work around this trusted certificates issue or assign this variable, but bare-metal deployments of Heimdall will need to either work around this issue themselves (such as by updating the system certificates) or manually export this variable if it is necessary.  In a Linux environment, that will look like `export NODE_EXTRA_CA_CERTS=/path/to/certificates.pem`. 

    NOTE: The file must be readable by the user that is running Node.js / Heimdall. 

### Services

#### Frontend
Heimdall is able to display a classification banner.
 - `CLASSIFICATION_BANNER_TEXT`: If a sensitivity classification banner should be shown to users, for example FOUO (if nothing is provided, no banner is shown)
 - `CLASSIFICATION_BANNER_TEXT_COLOR`: The color of the text on the sensitivity classification banner, if enabled (defaults to white)
 - `CLASSIFICATION_BANNER_COLOR`: The color of the sensitivity classification banner, if enabled (defaults to red)

Heimdall is able to display a warning banner on the file upload modal.
 - `WARNING_BANNER`: If a warning banner on the upload banner should be shown to users, for example 'STAGING ENVIRONMENT RESULTS ONLY' (if nothing is provided, no banner is shown)

#### Backend
**_Node and environment_**
 - `NODE_ENV`: The environment you're deploying Heimdall in, for general deployment use `production` (No default, must be set)
 - `PORT`: The port that Heimdall starts up on. (Defaults to port `3000`)
 - `HTTPS_PROXY`: The proxy to use for HTTPS connections, ex. http://my.proxy.com:8000.  (No default) 

    NOTE: setting this proxy will not apply to all network requests that Heimdall can do - you will likely need to set additional envvars to enable proxy usage in select areas. 
 - `EXTERNAL_URL`: The external URL for your Heimdall deployment, for example `https://heimdall.mitre.org`. (No default, must be set - ensure that the protocol (http vs https) is in the url too)
 - `UPGRADE_INSECURE_REQUESTS_DISABLED`: Enable when serving Heimdall in an HTTP-only environment - specifically, enabling this envvar will make Heimdall omit the upgrade-insecure-requests CSP response header thereby allowing Heimdall to pull its JS and CSS resources and display a GUI (if nothing is provided, defaults to false)

**_Default administrator_**
 - `ADMIN_EMAIL`: Email for default admin user (if nothing is provided, defaults to admin@heimdall.local)>
 - `ADMIN_USES_EXTERNAL_AUTH`: If the default admin user uses alternative/external authentication (if nothing is provided, defaults to false)
 - `ADMIN_PASSWORD`: To specify an administrator password that will be used during initial setup. (Will generate a random password by default, it will only be shown to you during the initial setup)

**_User account_**
 - `LOCAL_LOGIN_DISABLED`: If internal user login should be disallowed, in which case only alternative authentication providers can be used, (if nothing provided, defaults to false)
 - `REGISTRATION_DISABLED`: If public user registration should be disallowed, in which case only the administrator user can create users (defaults to false)
 - `ONE_SESSION_PER_USER`: If users are only allowed to be logged in on one browser (defaults to `false`)
 - `JWT_SECRET`: JSON Web Token Secret, you can quickly generate this by running `openssl rand -hex 128` (No default, must be set)
 - `JWT_EXPIRE_TIME`: How long you want each user session to last (e.g 30m, 1h, 1d. Default is `60s`)

**_API_**
 - `API_KEY_SECRET`: API Key Token Secret (no default, API keys are disabled if this is not set)
 - `MAX_FILE_UPLOAD_SIZE`: The maximum per-file evaluation upload size in MiB (Defaults to `50`; disabled with `0`)
 - `MAX_FILES_PER_UPLOAD`: The maximum number of files per evaluation upload (Defaults to `100`; disabled with `0`)
 - `MAX_UPLOAD_FIELD_SIZE`: The maximum size of each text metadata field in MiB (Defaults to `1`; disabled with `0`)

#### Database
 - `DATABASE_HOST`: The host where your PostgreSQL instance is running (Defaults to `127.0.0.1`)
 - `DATABASE_PORT`: The host where your PostgreSQL instance is running (Defaults to `5432`)
 - `DATABASE_USERNAME`: Username to authenticate to the database (Defaults to `postgres`)
 - `DATABASE_PASSWORD`: Password to authenticate to the database (Defaults to no password)>
 - `DATABASE_NAME`: Name of the database (Defaults to `heimdall-server-{$NODE_ENV}`)
 - `DATABASE_SSL`: Whether or not to use SSL certificate authentication (if nothing is provided, defaults to false)
 - `DATABASE_SSL_INSECURE`: Whether or not to ignore SSL issues (security risk if enabled, if nothing is provided, defaults to false)
 - `DATABASE_SSL_KEY`: Full path to SSL key OR the key itself (no default, must be set if using SSL)
 - `DATABASE_SSL_CERT`: Full path to SSL certificate OR the certificate itself (no default, must be set if using SSL)
 - `DATABASE_SSL_CA`: Full path to SSL certificate authority OR the certificate authority itself (no default, must be set if using SSL)

#### Reverse proxy
 - `NGINX_HOST`: Templated out as the `server_name` for the NGINX configuration (no default, must be set if using the provided example NGINX configuration)
 - `NGINX_CLIENT_MAX_BODY_SIZE`: Templated out as the `client_max_body_size` for the NGINX configuration (Defaults to `100m`; disabled with `0`)

***
### External Interfaces
Heimdall is capable of connecting to external interfaces for the purposes of retrieving scans. Due to the [Content Security Policy](https://developer.mozilla.org/en-US/docs/Web/HTTP/CSP) implemented by Heimdall Server it is necessary to provide the external host URL for each specific interface on the appropriate environment variable. The following variables are used for external interfaces:
 - `SPLUNK_HOST_URL`: The full Uniform Resource Locator (URL) for the Splunk host, optionally including port (defaults to :8089 if the client doesn't specify one), ex. `https://my.splunk.com`.
 - `TENABLE_HOST_URL`: The full URL for the Tenable.SC host, optionally including port (defaults to :443 if the client doesn't specify one). For multiple allowed hosts, wrap the value in quotes and separate with newlines, e.g. 
```
TENABLE_HOST_URL='https://a.example.com
https://b.example.com:8443'
```
Client-supplied host_url values not matching an entry in this list are rejected.

> [!NOTE] 
> If trying to access services from another domain and the URL variable is not set, the request is blocked because it violates the content security policy directive.

> [!IMPORTANT] 
> If the browser being used has [CORS](https://developer.mozilla.org/en-US/docs/Web/HTTP/CORS) enabled, it may be necessary to disable CORS. Please reference [Tenable.SC CORS Configuration](https://github.com/mitre/heimdall2/wiki/Heimdall-Interface-Connections#tenablesc-cors-configuration) for instruction on how to disable CORS on the browser.

#### Tenable Integration Connection Options

Heimdall supports two modes for connecting to Tenable.SC:

1. **Frontend Client Connection:**  
   Heimdall attempts to connect to the Tenable.SC host directly from the frontend client (browser). This method is straightforward but may encounter [CORS](https://developer.mozilla.org/en-US/docs/Web/HTTP/CORS) issues if the Tenable.SC host server does not allow cross-origin requests.

2. **Backend Proxy Connection:**  
   Heimdall can connect to the Tenable.SC host via its backend server acting as a reverse proxy. In this mode, API requests from the frontend are sent to Heimdall’s backend, which forwards them to the Tenable.SC host. This approach bypasses CORS restrictions and enables data retrieval, even when Heimdall and the Tenable instance are on different domains.

##### Controlling the Connection Method

- `FORCE_TENABLE_FRONTEND`: For controlling the connection method to Tenable.
  - If `FORCE_TENABLE_FRONTEND` is set to `true`, Heimdall will **always** use the frontend client to connect to Tenable.SC, regardless of proxy settings.  
    This is useful if you wish to manage CORS issues locally (e.g., by disabling CORS in your browser or configuring Tenable.SC to allow cross-origin requests).
  - If `FORCE_TENABLE_FRONTEND` is set to `false` or unset, Heimdall will use the backend reverse proxy connection when available, which is recommended to avoid CORS issues.

***

### Authentication
Heimdall Server supports multiple methods of authentication, currently we support:
 - Local Authentication
 - LDAP/Active Directory
 - Google OAuth
 - GitHub (Public/Enterprise) OAuth 
 - GitLab OAuth
 - Okta OAuth
 - OpenID Connect

Using alternative authentication providers will create a local user that will automatically update user information on every login. Users will not be able to update their information, instead they will be presented with the message "Some of the settings are managed by your identity provider".

#### If you would like support for another system, please open a feature request [here](https://github.com/mitre/heimdall2/issues/new?assignees=&labels=enhancement&template=feature_request.md&title=Add%20___%20Authentication%20Support).

> [!IMPORTANT] 
> Most strategies have their own values for Client ID, Client Secret, and extras (detailed below).  However, when setting up alternate authentication, the `EXTERNAL_URL` variable is required. 

#### LDAP:
The default values are centered towards Active Directory, but Heimdall will work with most standard LDAP setups.
 - `LDAP_ENABLED`: If you want to enable LDAP login (Defaults to false)
 - `LDAP_HOST`: Your LDAP target server (No default, must be set if using LDAP)
 - `LDAP_PORT`: Your LDAP target port (Defaults to 389)
 - `LDAP_BINDDN`: The Dn of the user you will use for lookups (No default, must be set if using LDAP)
 - `LDAP_PASSWORD`: The password for the previously specified BindDN (No default, must be set if using LDAP)
 - `LDAP_SEARCHBASE`: The organizational unit you want to search for users in (If using standard AD configuration you probably want `"OU=Users, DC=<yourdomain>, DC=local"`. No default, must be set if using LDAP)
 - `LDAP_SEARCHFILTER`: Your LDAP search filter (Defaults to `sAMAccountName={{username}}` for AD users)
 - `LDAP_NAMEFIELD`: The field that contains your LDAP users' full name. (Defaults to `name` for AD users)
 - `LDAP_MAILFIELD`: The field that contains your LDAP users' email address. (Defaults to `mail` for AD users)
 - `LDAP_SSL`: Whether or not to use SSL certificate authentication (if nothing is provided, defaults to false)>
 - `LDAP_SSL_INSECURE`: Whether or not to ignore SSL issues (security risk if enabled, if nothing is provided, defaults to false)>
 - `LDAP_SSL_CA`: Full path to SSL certificate authority OR the certificate authority itself (no default, must be set if using SSL)>

#### Google:
Create a Google Cloud Platform project and enable Oauth 2.0. For more instructions see [this](https://support.google.com/cloud/answer/6158849?hl=en).
- `GOOGLE_CLIENTID`: Your application's client ID (Looks like `xxxxxxx.apps.googleusercontent.com`. No default, must be set if using Google login)
- `GOOGLE_CLIENTSECRET`: Your application's client secret (No default, must be set if using Google Login)

> [!NOTE] 
> Your callback URL should be `https://<your.heimdall.instance>/authn/google/callback`

> [!TIP]
> Make sure to set the EXTERNAL_URL variable to the correct domain that is hosting the Heimdall server.


#### GitHub: 
You can use a GitHub OAuth App for this. Generate one [here](https://github.com/settings/developers). 
 - `GITHUB_CLIENTID`: Your application's client ID (No default, must be set if using GitHub login)
 - `GITHUB_CLIENTSECRET`: Your application's client secret (No default, must be set if using GitHub login)
 - `GITHUB_ENTERPRISE_INSTANCE_BASE_URL`: GitHub Enterprise Instance Base URL (Defaults to `https://github.com/`)
 - `GITHUB_ENTERPRISE_INSTANCE_API_URL`: GitHub Enterprise Instance API URL (Defaults to `https://api.github.com/`)
> [!NOTE] 
> Your callback URL should be `https://<your.heimdall.instance>/authn/github/callback`

> [!TIP]
> Make sure to set the EXTERNAL_URL variable to the correct domain that is hosting the Heimdall server.

#### GitLab: 
Use a GitLab application for this, generate one [here](https://docs.gitlab.com/ee/integration/oauth_provider.html#add-an-application-through-the-profile).
 - `GITLAB_CLIENTID`: Your application's client ID (No default, must be set if using GitLab login)
 - `GITLAB_CLIENTSECRET`: Your application's client secret (No default, must be set if using GitLab login)
 - `GITLAB_BASEURL`: The base URL for your Gitlab instance (Defaults to `https://gitlab.com`)
> [!NOTE] 
> Your callback URL should be `https://<your.heimdall.instance>/authn/gitlab/callback`

> [!TIP]
> Make sure to set the EXTERNAL_URL variable to the correct domain that is hosting the Heimdall server.

#### Okta:
Create an OAuth 2.0 app in Okta. For more instructions see [this](https://developer.okta.com/docs/guides/implement-oauth-for-okta/create-oauth-app/).

Okta integration is only successful with SSL enabled Heimdall deployments, i.e. `https://<your-heimdall-instance>`. Okta integration is also only available using OIDC - OpenID Connect as the Sign-in method.

*During the process of adding a client application (Heimdall) to use the Okta APIs the `Client Id` and `Client Secret` values are generated.*
 - `OKTA_DOMAIN`: Your assigned Okta domain (No default, if using Okta login either this variable or `OKTA_ISSUER`, `OKTA_AUTHORIZATION_URL`, `OKTA_TOKEN_URL`, and `OKTA_USER_INFO_URL` must be set)
 - `OKTA_ISSUER_URL`: Your Okta base URL, for example: `https://domain.octa.com` (No default, if using Okta login either `OKTA_AUTHORIZATION_URL`, `OKTA_TOKEN_URL`, `OKTA_USER_INFO_URL`, and this variable or `OKTA_DOMAIN` must be set)
 - `OKTA_AUTHORIZATION_URL`: Your Okta authorization endpoint, for example: `https://domain.octa.com/oauth2/v1/authorize` (No default, if using Okta login either `OKTA_ISSUER`, `OKTA_TOKEN_URL`, `OKTA_USER_INFO_URL`, and this variable or `OKTA_DOMAIN` must be set)
 - `OKTA_TOKEN_URL`: Your Okta token endpoint, for example: `https://domain.octa.com/oauth2/v1/token` (No default, if using Okta login either `OKTA_ISSUER`, `OKTA_AUTHORIZATION_URL`, `OKTA_USER_INFO_URL`, and this variable or `OKTA_DOMAIN` must be set)
 - `OKTA_USER_INFO_URL`: Your Okta user info endpoint, for example: `https://domain.octa.com/oauth2/v1/userinfo` (No default, if using Okta login either `OKTA_ISSUER`, `OKTA_AUTHORIZATION_URL`, `OKTA_TOKEN_URL`, and this variable or `OKTA_DOMAIN` must be set)
 - `OKTA_CLIENTID`: Your application's client ID (No default, must be set if using Okta login)
 - `OKTA_CLIENTSECRET`: Your application's client secret (No default, must be set if using Okta login)
 - `OKTA_USE_HTTPS_PROXY`: Enables proxy support when connecting with Okta.  (Defaults to false, requires the `HTTPS_PROXY` envvar also being set)
> [!NOTE] 
> Your callback URL should be `https://<your.heimdall.instance>/authn/okta_callback`.  Please note that this is a change from older versions of Heimdall where it was `https://<your.heimdall.instance>/authn/okta/callback`.

> [!TIP]
> Make sure to set the EXTERNAL_URL variable to the correct domain that is hosting the Heimdall server.

To test development for Okta integration, reference [this wiki](https://github.com/mitre/heimdall2/wiki/Heimdall-Authentication-Methods#testing-heimdall-server-integration-with-okta).

#### OpenID Connect
Use your own services supporting the [OpenID Connect Standard](https://openid.net/connect/).
 - `OIDC_NAME`: What you want your authentication method to be named within Heimdall (No default, must be set if using OIDC login)
 - `OIDC_ISSUER`: Your OIDC base URL, for example: `https://sample.us.auth0.com` (No default, must be set if using OIDC login)
 - `OIDC_AUTHORIZATION_URL`: Your OIDC authorization endpoint, for example: `https://sample.us.auth0.com/authorize` (No default, must be set if using OIDC login)
 - `OIDC_TOKEN_URL`: Your OIDC token endpoint, for example: `https://sample.us.auth0.com/oauth/token` (No default, must be set if using OIDC login)
 - `OIDC_USER_INFO_URL`: Your OIDC user info endpoint, for example: `https://sample.us.auth0.com/userinfo` (No default, must be set if using OIDC login)
 - `OIDC_CLIENTID`: Your OIDC Client ID (No default, must be set if using OIDC login)
 - `OIDC_CLIENT_SECRET`: Your OIDC Client Secret (No default, must be set if using OIDC login)
 - `OIDC_EXTERNAL_GROUPS`: Synchronize user groups from external OIDC provider; groups are not created automatically, users are only mapped into existing groups - true or false (defaults to false if not provided). 

    NOTE: Not recommended if you have any other authentication methods enabled. 
 - `OIDC_USES_PKCE_S256`: Enable PKCE support with the code challenge method being `S256` (Defaults to false, must be set if using PKCE, must not be set if you want to use the `plain` code challenge method)
 - `OIDC_USES_PKCE_PLAIN`: Enable PKCE support with the code challenge method being `plain` (Defaults to false, must be set if using PKCE, must not be set if you want to use the `S256` code challenge method). 

    NOTE: If you have set both `OIDC_USES_PKCE_S256` and `OIDC_USES_PKCE_PLAIN`, then `OIDC_USES_PKCE_S256` takes priority. 
 - `OIDC_USE_HTTPS_PROXY`: Enables proxy support when connecting with your OIDC provider.  (Defaults to false, requires the `HTTPS_PROXY` envvar also being set)
 - `OIDC_USES_VERIFIED_EMAIL`: Requires user accounts in your OIDC provider to have verified emails (Defaults to true)

> [!NOTE] 
> Your callback URL should be `https://<your.heimdall.instance>/authn/oidc_callback`.  Please note that this is a change from older versions of Heimdall where it was `https://<your.heimdall.instance>/authn/oidc/callback`.

> [!TIP]
> Make sure to set the EXTERNAL_URL variable to the correct domain that is hosting the Heimdall server.

> [!IMPORTANT]
> All user emails must be "verified" by your OIDC provider to prevent unauthorized access. With Keycloak for example, this is a field on the user's page in settings.