In order to generate an API key for a user programmatically, you must create a login session for either the admin account or the account of the user you wish to create an API key for.

To issue a JWT token for the user you wish to use to create the API key:
```bash
curl 'http://localhost:8080/authn/login' \
  -H 'Content-Type: application/json' \
  --data-raw '{"email":"<email>","password":"<password>"}'
```

The server will return a live JWT token in response:

```json
{
	"userID": "1",
	"accessToken": "eyJhbGc...rqA3Zo"
}
```

The access token can then be used to issue an API key for a user:
```bash
curl 'http://localhost:8080/apikeys' \
  -H 'Authorization: Bearer eyJhbGc...rqA3Zo' \
  -H 'Content-Type: application/json' \
  --data-raw '{"userId":"2","currentPassword":"<password>"}' \
  --compressed
```

The server will respond with the newly generated API key:
```json
{
	"id": "3",
	"name": null,
	"apiKey": "eyJhbGciOi...kPrGBVDOU"
}
```