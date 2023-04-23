Authentication
/api/authenticate
Parameters:

username: mattnunya94, required
password: string, required
Responses:

200 OK: Returns a JWT token that can be used to authenticate subsequent requests.

401 Unauthorized: Returns an error message if the credentials are invalid.

POST /api/authenticate
{
  "username": "johndoe",
  "password": "mypassword"
}

HTTP/1.1 200 OK
{
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
}
