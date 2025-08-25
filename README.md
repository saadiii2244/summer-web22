# Student Management App (Express + MongoDB + EJS)

Full-stack CRUD with authentication, search, sort, logging, and MongoDB Atlas. Ready for local dev and Vercel.

## Quick Start
1. Copy `.env.example` to `.env` and fill your MongoDB Atlas URI and SESSION_SECRET.
2. Install deps and run:
   ```bash
   npm install
   npm run dev
   ```
3. Visit http://localhost:3000

## Deploy to Vercel
- Push to GitHub → Import in Vercel.
- Add env vars: `MONGODB_URI`, `SESSION_SECRET`.
- Vercel routes all requests to `api/index.js` (serverless), static files from `/public`.

## Features
- Auth: Register/Login/Logout (session + Mongo store, password hashing).
- Students CRUD: Add/List/View/Edit/Delete.
- Search by name/department (MongoDB text index), Sort by GPA/Name.
- Middleware: request logging with timestamp + route.
- Validation: express-validator + Mongoose constraints.
- EJS + Bootstrap 5 UI.

## Routes
- `/` Home
- `/auth/register`, `/auth/login`, `POST /auth/logout`
- `/dashboard` (protected)
- `/students` list with search & sort
- `/students/add` create
- `/students/:id` details
- `/students/edit/:id` update (PUT)
- `/students/delete/:id` delete (DELETE)
