# SmartCart — E-Commerce Web Application Using MERN Stack
Week 4 capstone. React, Express, Node.js, MongoDB. Includes customer authentication, product browsing, cart, cash-on-delivery orders and admin product/order management.

## Local setup
Install Node.js 20+ and start local MongoDB or create a MongoDB Atlas database. In backend, copy `.env.example` to `.env`, configure MongoDB URI, a random JWT secret and optional admin credentials. Run `npm install` then `npm start`. In a second terminal, enter frontend, run `npm install` then `npm run dev`. Open http://localhost:5173.

## Deployment
Render: create a web service from the repository, root directory `backend`, build `npm install`, start `npm start`. Set MONGODB_URI, JWT_SECRET, ADMIN_EMAIL, ADMIN_PASSWORD and CLIENT_ORIGIN (your Vercel URL). Vercel: import repository, root directory `frontend`, framework Vite, set VITE_API_URL to your Render URL followed by `/api`. Redeploy after environment changes. Never commit actual .env files. Configure Atlas network access for the backend.

## Manual verification
Check /api/health, signup, login, product search, cart quantities, checkout, order history, admin product create/update/delete, order status update, and rejection of customer admin requests. Deployment URLs and actual test results should be recorded after running the application.
