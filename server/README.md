# Backend - Secure To-Do List API

## Setup
1. Install dependencies: `npm install`
2. Set up MongoDB and update `.env` with your connection string and JWT secret.
3. Run the server: `node app.js`

## Security Features
- Helmet for HTTP headers
- CSRF protection
- JWT authentication
- Input validation
- Password hashing

## Endpoints
- `POST /api/auth/register` - Register user
- `POST /api/auth/login` - Login user
- `GET /api/todos` - Get user's todos
- `POST /api/todos` - Create todo
- `PUT /api/todos/:id` - Update todo
- `DELETE /api/todos/:id` - Delete todo

## Security Advice
- Always use HTTPS in production
- Store secrets in environment variables
- Validate and sanitize all user input
- Keep dependencies up to date
- Never expose stack traces to users
