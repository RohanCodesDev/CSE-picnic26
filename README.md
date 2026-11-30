# CSE-Picnic

This repository contains two main directories:
- `frontend`: Next.js application with Tailwind CSS and Pages Router (`src/pages`).
- `backend`: Express.js REST API with CORS, dotenv, and Nodemon.

---

## Getting Started

### 1. Frontend (Next.js + Tailwind CSS + Pages Router)

Located in `frontend/`:
- **Directory Structure**:
  - `src/pages/` - Pages Router (`index.tsx`, `_app.tsx`, `_document.tsx`, `api/`)
  - `src/styles/` - Tailwind CSS styles (`globals.css`)
- **Commands**:
  ```bash
  cd frontend
  npm run dev      # Start development server on http://localhost:3000
  npm run build    # Build for production
  npm run start    # Start production server
  ```

### 2. Backend (Express.js)

Located in `backend/`:
- **Directory Structure**:
  - `src/index.js` - Server entry point with Express, CORS, and JSON parser
  - `.env` / `.env.example` - Environment configuration (default `PORT=5000`)
- **Commands**:
  ```bash
  cd backend
  npm run dev      # Start development server with Nodemon (auto-reload)
  npm start        # Start standard Node.js server
  ```
