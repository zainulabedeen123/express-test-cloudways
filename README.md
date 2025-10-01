# Cloudways Test Application

A simple Node.js test application built with Express.js for deployment on Cloudways.

## Features

- Basic Express.js server
- Multiple API endpoints for testing
- Health check endpoint
- JSON responses
- Environment variable support

## Installation

```bash
npm install
```

## Running the Application

```bash
npm start
```

The server will start on port 3000 by default (or the PORT environment variable if set).

## Available Endpoints

- `GET /` - Welcome message
- `GET /health` - Health check endpoint
- `GET /api/info` - Application information
- `POST /api/echo` - Echo endpoint (returns the posted data)

## Testing the Endpoints

### Using curl:

```bash
# Test root endpoint
curl http://localhost:3000/

# Test health endpoint
curl http://localhost:3000/health

# Test info endpoint
curl http://localhost:3000/api/info

# Test echo endpoint
curl -X POST http://localhost:3000/api/echo \
  -H "Content-Type: application/json" \
  -d '{"test": "data"}'
```

## Deployment on Cloudways

1. Push this code to your Git repository
2. Connect your Cloudways application to the repository
3. Set the PORT environment variable if needed
4. Deploy and access your application

## Environment Variables

- `PORT` - Server port (default: 3000)
- `NODE_ENV` - Environment mode (development/production)

