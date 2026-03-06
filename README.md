# Express User API

A Node.js Express API for user management with MongoDB and Mongoose.

## Features

- User registration with password hashing
- CRUD operations for users
- Email uniqueness validation
- Password hashing with bcrypt
- Input validation

## Installation

1. Clone the repository
2. Install dependencies:
   ```bash
   npm install
   ```

3. Create a `.env` file in the root directory with the following variables:
   ```
   MONGO_URI=mongodb://localhost:27017/express-user-api
   PORT=5000
   ```

4. Make sure MongoDB is running locally

5. Start the server:
   ```bash
   npm start
   ```
   Or for development:
   ```bash
   npm run dev
   ```

## API Endpoints

### Register User
- **POST** `/api/users/register`
- Body: `{ "name": "string", "email": "string", "password": "string" }`

### Get All Users
- **GET** `/api/users`

### Get User by ID
- **GET** `/api/users/:id`

### Update User
- **PUT** `/api/users/:id`
- Body: `{ "name": "string", "email": "string", "password": "string" }` (any field optional)

### Delete User
- **DELETE** `/api/users/:id`

## Testing

Use Postman or any REST client to test the endpoints. All endpoints return JSON responses.

Example registration request:
```json
{
  "name": "John Doe",
  "email": "john@example.com",
  "password": "password123"
}
```

Passwords are hashed and never returned in API responses.

## Error Handling

- 400: Bad Request (validation errors, duplicate email, invalid ID)
- 404: Not Found (user not found)
- 500: Internal Server Error

## Dependencies

- Express
- Mongoose
- bcryptjs
- dotenv