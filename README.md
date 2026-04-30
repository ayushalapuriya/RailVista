# RailVista

RailVista is a full-stack train journey platform with a React + Vite frontend and a Node.js + Express + MongoDB backend.

## Project Structure

```
RailVista/
	train-journey-frontend/   # React application (Vite)
	train-journey-backend/    # Express API + MongoDB
```

## Tech Stack

- Frontend: React 18, Vite, React Router, Axios, Leaflet
- Backend: Node.js, Express, Mongoose, JWT, bcrypt
- Database: MongoDB Atlas

## Prerequisites

- Node.js 18+ (recommended)
- npm 9+
- MongoDB connection string (Atlas or local)

## Local Setup

### 1. Clone and install dependencies

```bash
git clone <your-repo-url>
cd RailVista

cd train-journey-backend
npm install

cd ../train-journey-frontend
npm install
```

### 2. Configure backend environment

Create `train-journey-backend/.env`:

```env
PORT=5000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_strong_secret
```

### 3. Run the backend

```bash
cd train-journey-backend
npm start
```

Backend runs on `http://localhost:5000` by default.

### 4. Run the frontend

```bash
cd train-journey-frontend
npm run dev
```

Frontend runs on the local Vite URL (usually `http://localhost:5173`).

## Available Scripts

### Frontend (`train-journey-frontend`)

- `npm run dev` - Start Vite dev server
- `npm run build` - Build production bundle
- `npm run preview` - Preview production build
- `npm run lint` - Run ESLint
- `npm run deploy` - Deploy frontend build via `gh-pages`

### Backend (`train-journey-backend`)

- `npm start` - Start backend using nodemon

## API Routes (Backend)

Base URL: `http://localhost:5000`

- `/api/auth` - User authentication (signup/login)
- `/api/marked-points` - Save/list/delete marked map points
- `/api/lost-and-found` - Lost and found reporting/search
- `/api/reports` - Crowd/rush report submission and lookup
- `/api/admin` - Admin operations for reports/items

## Deployment Notes

- Frontend package has `homepage` configured for GitHub Pages deployment.
- Some frontend API files currently point to a hosted backend URL. For local development, align frontend API base URLs to your local backend.

## Security Note

If secrets were committed earlier (for example in `.env`), rotate them immediately and keep them out of Git going forward.
