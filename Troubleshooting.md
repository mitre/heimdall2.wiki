Some common issues have occurred while deploying Heimdall. Below are the ones that we know of:

### OpenID Connect/OAuth

Error: Logging in with Keycloak gives an unable to validate state error.

Solution: Enable oAuth compatibility mode "Exclude Session State From Authentication Response".

![image](https://user-images.githubusercontent.com/66680985/157309486-1739f6cd-9fa4-4aa0-b06d-b71505c834be.png)

---

Error: Server is unable to validate session tokens when authenticating with an external provider

Solution: Ensure the Heimdall server is able to communicate with your authentication provider. If you use your own SSL certificates, ensure they are accessible within your Heimdall host (server/container) and specify their path as an environment variable with `NODE_EXTRA_CA_CERTS=/path/to/your/certificate.crt`

---

Error: User emails are not verified by your identity provider.

Solution: 
The OpenID Connect Standard provides a field for "email_verified", this is validated to ensure that a user cannot add their own unverified email to your identity provider and use it to login to Heimdall. 


Ensure users have the "Email Verified" field enabled:
![image](https://user-images.githubusercontent.com/66680985/157311642-412b2f3b-0ab0-4793-8aff-2dbc94d9d110.png)
