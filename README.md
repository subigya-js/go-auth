# Go Authentication API

This project is a Go-based authentication API using Gin framework and MongoDB.

## Features

- User signup
- User login
- JWT-based authentication
- Protected routes

## Setup

1. Clone the repository
2. Install dependencies: `go mod tidy`
3. Set up your `.env` file with the necessary environment variables (see `.env.template`)
4. Run the server: `go run main.go`

## API Endpoints

- POST `/signup`: Create a new user account
- POST `/login`: Authenticate and receive a JWT
- GET `/dashboard`: A protected route that requires authentication

## Technologies Used

- Go
- Gin Web Framework
- MongoDB
- JWT for authentication
