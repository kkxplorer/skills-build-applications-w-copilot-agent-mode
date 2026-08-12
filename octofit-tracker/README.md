# OctoFit Tracker

A modern multi-tier fitness tracking application built with React 19, Express.js, and MongoDB.

## Project Structure

```
octofit-tracker/
├── frontend/          # React 19 + Vite application
├── backend/           # Node.js + Express + TypeScript API
└── docker-compose.yml # Docker compose configuration
```

## Technology Stack

### Frontend
- **React 19** - Latest React version
- **Vite** - Fast build tool and dev server
- **Oxlint** - Fast linter

### Backend
- **Node.js** - Runtime
- **Express.js** - Web framework
- **TypeScript** - Type safety
- **Mongoose** - MongoDB ODM

### Database
- **MongoDB** - NoSQL database

## Services & Ports

| Service | Port | Environment |
|---------|------|-------------|
| Frontend (Vite Dev Server) | `5173` | http://localhost:5173 |
| Backend (Express API) | `8000` | http://localhost:8000 |
| MongoDB | `27017` | mongodb://localhost:27017 |

## Quick Start

### Development Mode (Without Docker)

#### 1. Start MongoDB
Ensure MongoDB is running on port 27017 or adjust the connection string in the backend.

#### 2. Start Backend
```bash
cd octofit-tracker/backend
npm run dev
```
The backend server will start on http://localhost:8000

#### 3. Start Frontend (in a new terminal)
```bash
cd octofit-tracker/frontend
npm run dev
```
The frontend will be available at http://localhost:5173

### Using Docker Compose

```bash
cd octofit-tracker
docker-compose up
```

This will start:
- MongoDB on port 27017
- Backend API on port 8000
- Frontend on port 5173

## Available Scripts

### Frontend
```bash
cd octofit-tracker/frontend
npm run dev     # Start dev server
npm run build   # Build for production
npm run lint    # Run linter
npm run preview # Preview production build
```

### Backend
```bash
cd octofit-tracker/backend
npm run dev     # Start dev server with ts-node
npm run build   # Compile TypeScript to JavaScript
npm run start   # Run compiled server
npm test        # Run tests (not configured yet)
```

## Environment Variables

### Backend
- `PORT` - Server port (default: 8000)
- `MONGODB_URI` - MongoDB connection string (default: mongodb://localhost:27017/octofit-tracker)
- `NODE_ENV` - Environment (development/production)

## API Endpoints

### Health Check
- `GET /` - Returns API status
- `GET /health` - Health check endpoint

## Project Setup Notes

- Frontend is configured with React 19 and Vite for fast development
- Backend uses TypeScript with strict type checking
- MongoDB connection is configured to auto-connect on server startup
- CORS and other middleware can be added as needed
- Both services support hot reloading in development

## Next Steps

1. Add MongoDB models and schemas in `backend/src/models/`
2. Create API routes in `backend/src/routes/`
3. Build React components in `frontend/src/components/`
4. Configure environment variables for different environments
5. Add authentication and authorization
6. Implement error handling middleware
7. Add request validation
8. Configure logging
