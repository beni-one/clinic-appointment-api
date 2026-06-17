## Authentication

This Clinic Appointment API uses simple bearer-token authentication.

### Test Account

Username: `admin`  
Password: `clinic123`

### Login Endpoint

Use this endpoint to get an access token:

`POST /login`

Successful login returns:

```json
{
  "access_token": "clinic-secret-token",
  "token_type": "bearer"
}
````

### Protected Endpoints

The following endpoints require a bearer token:

* `GET /me`
* `GET /appointments`
* `GET /appointments/{appointment_id}`
* `POST /appointments`
* `PUT /appointments/{appointment_id}`
* `DELETE /appointments/{appointment_id}`

To access these endpoints in Swagger UI, click **Authorize** and enter:

```text
clinic-secret-token
```

### Educational Limitation

This authentication method is only for laboratory practice. It uses a fixed username, password, and token. A real system should use password hashing, database-stored users, secure tokens, token expiration, HTTPS, and proper role-based access control.

```

I-paste lang ni sa pinaka-ubos sa README.md.
```
