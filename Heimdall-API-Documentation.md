<details>
<summary>How to Generate an API Key for a Group</summary>

</details>


<details>
<summary>Programmatic API Key Generation</summary>
In order to generate an API key for a user programmatically, you must create a login session for either the admin account or the account of the user for which you wish to create an API key.

## Login:
```bash
curl '<your-heimdall-instance>:<PORT>/authn/login' \
  -H 'Content-Type: application/json' \
  --data-raw '{"email":"<email>","password":"<password>"}'
```
*NOTES:*
- If you are running Heimdall via a local Docker deployment, you may not need a `PORT`, given that it is likely running on standard `443` or `80`.
- Add `-k` to ignore SSL certificate validation. This is unsafe. Do not use in production.
- If your login is handled through a third party authentication service, you must complete the third party login flow programmatically or insert a user record into the database containing the email address of the user for which you wish to create the API key

## The server will return a live JWT token in response:

```json
{
	"userID": "1",
	"accessToken": "eyJhbGc...rqA3Zo"
}
```

## The access token can then be used to issue an API key for a user:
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

## The server will respond with the newly generated API key:
```json
{
	"id": "3", // This is the ID of the API key
	"name": null,
	"apiKey": "eyJhbGciOi...kPrGBVDOU"
}
```
</details>

