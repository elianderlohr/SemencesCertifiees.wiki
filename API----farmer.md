## API Documentation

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