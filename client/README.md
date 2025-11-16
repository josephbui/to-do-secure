# Frontend - Secure To-Do List App

## Setup
1. Install dependencies: `npm install`
2. Start the app: `npm start`

## Security Features
- Input validation
- JWT storage in httpOnly cookies (recommended)
- CSRF token handling
- HTTPS configuration

## Security Advice
- Never store JWTs in localStorage
- Use HTTPS for all API requests
- Validate and sanitize user input
- Keep dependencies up to date
