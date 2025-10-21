# RentCars.com

A full-stack car rental application with a React (Vite) frontend and a Node.js/Express backend. Uses MongoDB (via Mongoose) for data, Stripe for payments, and Cloudinary for image uploads.

## Project Structure
```
RentCars.com/
├── Backend/           # Express API, MongoDB models, routes, middleware
└── Frontend/          # React + Vite app, pages, components, stores
```

## Tech Stack
- Backend: Node.js, Express, Mongoose, JWT, Cloudinary, Stripe
- Frontend: React, Vite, Axios, Zustand, Tailwind
- Database: MongoDB (Atlas or local)

## Prerequisites
- Node.js 18+
- MongoDB connection (Atlas URI or local)
- Stripe test keys
- Cloudinary account

## Setup
### 1) Backend
1. Navigate: `cd Backend`
2. Install deps: `npm install`
3. Configure environment: create or update `.env` (see sample below)
4. Start server: `node index.js`
   - Optional: auto-reload with Nodemon (`npm i -g nodemon`) then `nodemon index.js`

### 2) Frontend
1. Navigate: `cd Frontend`
2. Install deps: `npm install`
3. Start dev server: `npm run dev`
   - Default URL: `http://localhost:5173`

## Environment Variables
### Backend `.env` example
```
PORT=5000
MONGODB_URI=<your_mongodb_uri>
JWT_SECRET=<your_jwt_secret>
Stripe_Secret_key=<your_stripe_secret_key>
ORIGIN=http://localhost:5173
NODE_ENV=development

Cloudinary_Cloud_Name=<your_cloud_name>
Cloudinary_API_KEY=<your_api_key>
Cloudinary_API_SECRET=<your_api_secret>
```
Notes:
- `ORIGIN` must match the frontend URL exactly, including port (e.g., `http://localhost:5173`).
- Do not quote values; use plain text.
- Keep secrets out of version control.

### Frontend
- The API base URL is configured in `Frontend/src/utils/axiosInstance.js`:
  - `baseURL: 'http://localhost:5000/api'`
  - `withCredentials: true` (cookies used for auth)

## Running
- Backend: `cd Backend && node index.js` (API on `http://localhost:5000`)
- Frontend: `cd Frontend && npm run dev` (app on `http://localhost:5173`)

Visit the app at `http://localhost:5173`.

## API
- Base: `http://localhost:5000/api`
- Detailed endpoints are documented in `Backend/README.md`.

## CORS & Cookies
- Backend enables CORS with credentials and checks allowed origins.
- If you see a CORS error:
  - Ensure `Backend/.env` `ORIGIN` matches your frontend URL.
  - Restart the backend after any `.env` changes.
  - Use the shared `axiosInstance` for requests (it sets `withCredentials: true`).
- For production cross-site cookies, set `sameSite='none'` and `secure=true` when setting cookies.

## Payments (Stripe)
- Backend uses `Stripe_Secret_key` for sessions.
- Frontend uses a publishable key with `loadStripe`; ensure keys are valid test keys.

## Images (Cloudinary)
- Config in `Backend/config/cloudinary.js`.
- Car image uploads store secure URLs returned by Cloudinary.

## Scripts
### Frontend
- `npm run dev` – start Vite dev server
- `npm run build` – build production assets
- `npm run preview` – preview built assets

### Backend
- `node index.js` – start API server
- Optional: `nodemon index.js` – requires global nodemon

## Troubleshooting
- MongoDB connection errors: verify `MONGODB_URI` and network access.
- CORS errors: check `ORIGIN` and port alignment; restart backend.
- 401/403: ensure you are logged in; JWT cookie present.
- Stripe errors: verify keys and redirect URLs.
- Cloudinary errors: confirm credentials and image payloads.

## License
This project is for learning/demo purposes. Add an appropriate license if you plan to distribute it.