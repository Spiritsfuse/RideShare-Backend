# Rideshare API

A Spring Boot REST API for a rideshare application with user and driver roles.

## Author

- GitHub: [spiritsfuse](https://github.com/spiritsfuse)

## API Endpoints

### Authentication

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST   | `/api/auth/register` | Register a new user or driver |
| POST   | `/api/auth/login`    | Login and receive JWT token |

**Register Request:**
```json
{
  "username": "string (min 3 chars)",
  "password": "string (min 4 chars)",
  "role": "ROLE_USER or ROLE_DRIVER"
}
```

**Login Request:**
```json
{
  "username": "string",
  "password": "string"
}
```

**Login Response:**
```json
{
  "token": "jwt-token",
  "username": "string",
  "role": "string"
}
```

### User Endpoints (requires `ROLE_USER`)

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET    | `/api/v1/user/rides` | Get all rides for authenticated user |
| POST   | `/api/v1/rides`      | Create a new ride request |
| POST   | `/api/v1/rides/{rideId}/complete` | Mark a ride as completed |

**Create Ride Request:**
```json
{
  "pickupLocation": "string",
  "dropLocation": "string"
}
```

### Driver Endpoints (requires `ROLE_DRIVER`)

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET    | `/api/v1/driver/rides/requests` | View all pending ride requests |
| POST   | `/api/v1/driver/rides/{rideId}/accept` | Accept a ride request |
| POST   | `/api/v1/rides/{rideId}/complete` | Mark a ride as completed |

### Ride Response Format

```json
{
  "id": "string",
  "userId": "string",
  "driverId": "string",
  "pickupLocation": "string",
  "dropLocation": "string",
  "status": "REQUESTED | ACCEPTED | COMPLETED",
  "createdAt": "timestamp"
}
```

## Authentication

All endpoints under `/api/v1/*` require a valid JWT token in the `Authorization` header:

```
Authorization: Bearer <token>
```
