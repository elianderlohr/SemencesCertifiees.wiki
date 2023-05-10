## API Documentation

## Farmer Endpoint

### POST /login

#### Request Parameters

The API expects a JSON object in the request body with the following parameters:

- `phone` (string, required): The phone number of the user to be authenticated.
- `pin` (string, required): The PIN of the user to be authenticated.

#### Response

If successful, the API will respond with a status code of 200 and the message "Login successful". If the request is invalid or authentication fails, the API will respond with an appropriate error message and status code:

- 400: Phone or pin not set
- 401: User does not exist or wrong pin
- 500: Server error

### GET /signedin

#### Response

The API will respond with a JSON object containing the following parameters:

- `loggedIn` (boolean): Whether the user is logged in or not.
- `userId` (integer): The ID of the logged-in user.
- `role` (string): The role of the logged-in user.
- `phone` (string): The phone number of the logged-in user.
- `language` (string): The language of the logged-in user.

If the user is not logged in or there is an error, the API will respond with:

- 200: `{ loggedIn: false }`

#### Error

If there is a server error, the API will respond with:

- 500: `{ loggedIn: false }`

### POST /logout

#### Request Parameters

This API endpoint does not expect any parameters.

#### Response

If successful, the API will respond with a status code of 200 and the message "Logout successful".

### POST /account

#### Request Parameters

This API endpoint does not expect any parameters.

#### Response

The API will respond with a JSON object containing the following parameters:

- `id` (integer): The ID of the logged-in user.
- `phone` (string): The phone number of the logged-in user.
- `signup_date` (date): The date when the user signed up.
- `certificates` (integer): The number of certificates associated with the logged-in user.

If there is a server error, the API will respond with:

- 500: "Error: Server error"

### GET /certificates

#### Request Parameters

This API endpoint does not expect any parameters.

#### Response

The API will respond with a JSON array containing the following parameters for each certificate:

- `id` (integer): The ID of the certificate.
- `title` (string): The title of the certificate.
- `issued_date` (date): The date when the certificate was issued.
- `validity` (integer): The validity of the certificate in months.
- `farmer_id` (integer): The ID of the farmer associated with the certificate.

If there is a server error, the API will respond with:

- 500: "Error: Server error"

## Laboratory Endpoint

### `/login`
This route handles authentication of a laboratory user and generates a JWT token. It expects a `POST` request with `username` and `password` fields in the request body. If successful, it returns a `200` response with the message "Login successful" and sets a session token.

Potential Errors:
- If `username` or `password` is missing in the request body, the endpoint returns a `400` response with the message "Error: Username or Password not set".
- If the laboratory user doesn't exist in the database, the endpoint returns a `401` response with the message "Error: User does not exist".
- If the password provided doesn't match the laboratory user's password, the endpoint returns a `401` response with the message "Error: Wrong password".
- If there is an error on the server-side, the endpoint returns a `500` response with the message "Error: Server error".

### `/signedin`
This route returns information about the currently signed in laboratory user. It expects a `GET` request and expects the JWT token to be stored in the session. If successful, it returns a `200` response with the laboratory user's information.

Potential Errors:
- If there is no session token and no local token, the endpoint returns a `401` response with the message "Error: Unauthorized".
- If there is an error decoding the token or retrieving the laboratory user's information, the endpoint returns a `401` response with the message "Error: Unauthorized".
- If the laboratory user's role is not set to "laboratory", the endpoint returns a `401` response with the message "Error: Unauthorized".

#### POST `/logout`

This endpoint logs out the user and destroys the session.

##### Request

- Middleware: `requirements.requireLaboratorySession`
- No request body is needed.
- No query parameters are needed.

##### Response

- `200 OK` on success with response body `"Logout successful"`.
- `500 Internal Server Error` if an error occurs on the server.

#### POST `/account`

This endpoint retrieves user information from the database.

##### Request

- No middleware is used.
- No request body is needed.
- No query parameters are needed.

##### Response

- `200 OK` on success with response body containing the user information as an object with the properties `id`, `username`, `signup_date`, and `certificates`.
- `500 Internal Server Error` if an error occurs on the server.

#### GET `/certificates`

This endpoint retrieves the certificates for a user.

##### Request

- Middleware: `requirements.requireLaboratorySession`
- No request body is needed.
- The query parameter `search` is optional and can be used to filter the results by phone number.

##### Response

- `200 OK` on success with response body containing an array of certificate objects, each with the properties `id`, `issued_date`, `laboratory_id`, `farmer_id`, and `phone`.
- `500 Internal Server Error` if an error occurs on the server.

##### Potential Errors

- `500 Internal Server Error` if an error occurs while querying the database.