This page is use to record any issues encountered while configuring, deploying Heimdall, as well as any other development configuration and setup issues. 

Below are the some of known issues and how to remediate them.

<details>
  <summary>OpenID Connect/OAuth</summary>
    Error: Logging in with Keycloak gives an unable to validate state error.

    Solution: Enable oAuth compatibility mode "Exclude Session State From Authentication Response".

   ![image](https://user-images.githubusercontent.com/66680985/157309486-1739f6cd-9fa4-4aa0-b06d-b71505c834be.png)

   ---

   Error: Server is unable to validate session tokens when authenticating with an external provider

   Solution: Ensure the Heimdall server is able to communicate with your authentication provider. If you use your own SSL certificates, ensure they are 
   accessible within your Heimdall host (server/container) and specify their path as an environment variable with 
   `NODE_EXTRA_CA_CERTS=/path/to/your/certificate.crt`

   ---

   Error: User emails are not verified by your identity provider.

   Solution: 
   The OpenID Connect Standard provides a field for "email_verified", this is validated to ensure that a user cannot add their own unverified email to 
   your identity provider and use it to login to Heimdall. 


   Ensure users have the "Email Verified" field enabled:
   ![image](https://user-images.githubusercontent.com/66680985/157311642-412b2f3b-0ab0-4793-8aff-2dbc94d9d110.png)
</details>
<details>
  <summary>Setting Up Heimdall Server in Windows</summary>

   **NOTE:**

    This issue occurs if you are using both Windows and WSL terminals - To avoid the issue entirely, don't mixed terminals while installing or 
    running Heimdall. Either use a Windows or WSL terminal for the entire installation process.

   After downloading the local copy of the repository and invoking the `yarn install` the `heimdall2\node_modules\@heimdall` and the `heimdall2\apps\backend\node_modules\@heimdall` link directories are not accessible.

   PROBLEM: heimdall2\node_modules\\@heimdall links not visible/accessible

   SOLUTION: Create a Directory Junction hard link using the [mklink command](https://www.howtogeek.com/16226/complete-guide-to-symbolic-links-symlinks-on-windows-or-linux/). 

   Step 1: Go to the  heimdall2\node_modules\\@heimdall folder (use file explore)

   Step 2: If the following directories are presented delete them: (cypress-tests, interfaces, and password-complexity)

   Step 3: Open a command prompt with admin privileges' in the @heimdall directory

   Step 4: Create the hard links as follows:

     mklink /J "cypress-tests" "../../test"
     mklink /J "interfaces" "../../libs/interfaces"
     mklink /J "password-complexity" "../../libs/password-complexity"

   PROBLEM: heimdall2\apps\backend\node_modules\\@heimdall links not visible/accessible

   SOLUTION: Follow the steps listed above to delete the directories (`interfaces` and `password-complexity`) and create the links as follows:

     mklink /J "interfaces" "../../../../libs/interfaces"
     mklink /J "password-complexity" "../../../../libs/password-complexity"

*NOTE* make sure to be in the heimdall2\apps\backend\node_modules\\@heimdall before creating the links
</details>
<details>
  <summary>SSL Errors When Running In HTTP-Only Mode</summary>

PROBLEM: The Heimdall app in HTTP-only mode does not render while the console displays SSL errors as Heimdall tries to pull down the JS and CSS bundles.

<img width="800" height="471" alt="heimdall_ssl_protocol_error_upgrade_insecure_requests_failure" src="https://github.com/user-attachments/assets/0d537b8d-157e-4b67-916c-6e378f18fde8" />

SOLUTION: Set the `UPGRADE_INSECURE_REQUESTS_DISABLED` envvar to `true` so that the UPGRADE_INSECURE_REQUESTS header is not set to its default state of being enabled.
</details>