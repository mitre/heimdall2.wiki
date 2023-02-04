<details>
<summary>Heimdall CRUD Capabilities</summary>

# Heimdall CRUD Capabilities

Heimdall provides the following capabilities via CRUD operations:

* Upload scans from a pipeline of command line
* Programmatic API Key Generation
* Associate API keys to users and groups

</details>

<details>
<summary>How to Generate an API Key for a Group</summary>

# How to Generate an API Key for a Group

Heimdall provides the ability for groups to have API key to be used with the API to communicate with the application via the CLI.

To add a API key to a group, select "My Groups" from the user menu:
<div align="center">
 <img src="https://user-images.githubusercontent.com/13986875/216745957-c8632fe0-50a1-4057-8ccc-c3d2b3dbe480.png">
</div>

Select the "Edit" pencil icon to open the "Update Groups" dialog window:
<div align="center">
 <img src="https://user-images.githubusercontent.com/13986875/216745900-37ccdf52-ee7f-4b0f-9a72-af7ae8909339.png">
</div>
On the "Update Groups" dialog window, click on "Manage API KEYS" link to open the "Group API Keys" dialog window:
<div align="center">
 <img src="https://user-images.githubusercontent.com/13986875/216746343-a416841f-c25e-451b-9c63-06dd37f5134d.png">
</div>
The "Group API Keys" dialog window allows the user to do the following:

* Add an API Key to the group
* Regenerate an new API Key (if the old one is lost or compromised)
* Delete an API Key 

<div align="center">
 <img src="https://user-images.githubusercontent.com/13986875/216746900-97f06fe5-c204-43b7-8ff7-aaaf4c0b6a79.png">
</div>

</details>

<details>
<summary>Programmatic API Key Generation</summary>

# Programmatic API Key Generation

In order to generate an API key for a user programmatically, you must create a login session for either the admin account or the account of the user for which you wish to create an API key.

## Login via API
```bash
curl '<your-heimdall-instance>:<PORT>/authn/login' \
  -H 'Content-Type: application/json' \
  --data-raw '{"email":"<email>","password":"<password>"}'
```
*NOTES:*
- If you are running Heimdall via a local Docker deployment, you may not need a `PORT`, given that it is likely running on standard `443` or `80`.
- Add `-k` to ignore SSL certificate validation. This is unsafe. Do not use in production.
- If your login is handled through a third party authentication service, you must complete the third party login flow programmatically or insert a user record into the database containing the email address of the user for which you wish to create the API key

## The server will return a live JWT token in response

```json
{
	"userID": "1",
	"accessToken": "eyJhbGc...rqA3Zo"
}
```

## The access token can then be used to issue an API key for a user
```bash
curl 'http://localhost:8080/apikeys' \
  -H 'Authorization: Bearer eyJhbGc...rqA3Zo' \
  -H 'Content-Type: application/json' \
  --data-raw '{"userId":"<User ID>","currentPassword":"<Password>"}' \
  --compressed

or

curl 'http://localhost:8080/apikeys' \
  -H 'Authorization: Bearer eyJhbGc...rqA3Zo' \
  -H 'Content-Type: application/json' \
  --data-raw '{"userEmail":"<User Email>","currentPassword":"<Password>"}' \
  --compressed
```

## The server will respond with the newly generated API key
```json
{
	"id": "3", // This is the ID of the API key
	"name": null,
	"apiKey": "eyJhbGciOi...kPrGBVDOU"
}
```
</details>

