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

#### POST `/login`
This route handles authentication of a laboratory user and generates a JWT token. It expects a `POST` request with `username` and `password` fields in the request body. If successful, it returns a `200` response with the message "Login successful" and sets a session token.

Potential Errors:
- If `username` or `password` is missing in the request body, the endpoint returns a `400` response with the message "Error: Username or Password not set".
- If the laboratory user doesn't exist in the database, the endpoint returns a `401` response with the message "Error: User does not exist".
- If the password provided doesn't match the laboratory user's password, the endpoint returns a `401` response with the message "Error: Wrong password".
- If there is an error on the server-side, the endpoint returns a `500` response with the message "Error: Server error".

#### GET `/signedin`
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

## Certificates Endpoint

### POST /
Adds a certificate to the database for a farmer.

**Request Body**
- `phone` (string): The phone number of the farmer.
- `pin` (string): The pin of the farmer.
- `species` (string): The species of the crop.
- `campaign` (string): The campaign of the crop.
- `germination` (string): The germination of the crop.
- `variety` (string): The variety of the crop.
- `batch_number` (string): The batch number of the crop.
- `purity` (number): The purity of the crop.
- `language` (string): The language preference of the farmer (either "en" or "fr").

**Response**
- If successful, returns a JSON object with the `id` of the certificate added to the database.
- If unsuccessful due to invalid input, returns a 400 status code and an error message.
- If unsuccessful due to incorrect role, returns a 401 status code and an error message.
- If unsuccessful due to server error, returns a 500 status code and an error message.

**Potential Errors**
- `Error: Wrong role`: The decoded role of the token is not "laboratory".
- `Error: Invalid phone number`: The phone number contains invalid characters.
- `Error: Phone or pin not set`: The phone number or pin is not set.
- `Error: Species not set`: The species is not set.
- `Error: Campaign not set`: The campaign is not set.
- `Error: Germination not set`: The germination is not set.
- `Error: Variety not set`: The variety is not set.
- `Error: Batch number not set`: The batch number is not set.
- `Error: Purity not set`: The purity is not set.
- `Error: Language not supported or set`: The language preference is not "en" or "fr".
- `Error: Server error`: There was a problem with the server.

### POST /update
Updates a certificate in the database for a laboratory.

**Request Body**
- `id` (number): The ID of the certificate to be updated.
- `species` (string): The updated species of the crop.
- `campaign` (string): The updated campaign of the crop.
- `germination` (string): The updated germination of the crop.
- `variety` (string): The updated variety of the crop.
- `batch_number` (string): The updated batch number of the crop.
- `purity` (number): The updated purity of the crop.
- `language` (string): The updated language preference of the farmer.

**Response**
- If successful, returns a JSON object with the `id` of the updated certificate.
- If unsuccessful due to invalid input, returns a 400 status code and an error message.
- If unsuccessful due to incorrect role, returns a 401 status code and an error message.
- If unsuccessful due to server error, returns a 500 status code and an error message.

**Potential Errors**
- `Error: Wrong role`: The decoded role of the token is not "laboratory".
- `Error: Server error`: There was a problem with the server.

### DELETE /
Deletes a certificate from the database for a laboratory.

**Request Body**
- `id` (number): The ID of the certificate to be deleted.

**Response**
- If successful, returns a string confirming that the certificate was deleted.
- If unsuccessful due to invalid input, returns a 400 status code and an error message.
- If unsuccessful due to incorrect role, returns a 401 status code and an error message.
- If unsuccessful due to server error, returns a 500 status code and an error message.

**Potential Errors**
- `Error: Wrong role`: The decoded role of the token is not "laboratory".
- `Error: Server error`: There was a problem with the server.

### GET /:id
Retrieves a certificate from the database for a farmer or laboratory.

**Parameters**
- `id` (number): The ID of the certificate to be retrieved.

**Response**
- If successful and the certificate belongs to the laboratory, returns a JSON object with the certificate data.
- If successful and the certificate belongs to the farmer, returns a JSON object with the certificate data.
- If unsuccessful due to invalid input, returns a 400 status code and an error message.
- If unsuccessful due to incorrect role or unauthorized access, returns a 401 status code and an error message.
- If unsuccessful due to server error, returns a 500 status code and an error message.

**Potential Errors**
- `Error: Not logged in`: The user is not logged in.
- `Error: Not authorized`: The certificate does not belong to the logged in user.
- `Error: Not authorized`: The user does not have the correct role.
- `Error: Server error`: There was a problem with the server.

### GET /view/:id
Retrieves a certificate from the database using the view ID.

**Parameters**
- `id` (number): The view ID of the certificate to be retrieved.

**Response**
- If successful, returns a JSON object with the certificate data.
- If unsuccessful due to invalid input, returns a 400 status code and an error message.
- If unsuccessful due to server error, returns a 500 status code and an error message.

**Potential Errors**
- `Error: Server error`: There was a problem with the server.