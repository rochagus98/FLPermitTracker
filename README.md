[README.md](https://github.com/user-attachments/files/21692565/README.md)
# FLPermitTracker - Ready Repo

## Overview
This repo contains a simple backend (Node/Express) and frontend (React + Vite) for PermitTrackFL.
Backend reads from a Supabase Postgres table `permits`. Frontend displays permits older than 1 year.

## Quick start - Supabase
1. Create a Supabase project.
2. In SQL editor, run `db_seed.sql` to create & seed the `permits` table.
3. Copy `Project URL` and `anon` key from Supabase Settings -> API.

## Backend
1. `cd backend`
2. `npm install`
3. Copy `.env.example` to `.env` and fill values:
   - SUPABASE_URL=...
   - SUPABASE_KEY=...
4. `npm start`

## Frontend
1. `cd frontend`
2. `npm install`
3. Set environment variable when running: `VITE_API_URL` or edit `import.meta.env`.
   Example (Mac/Linux): `export VITE_API_URL='https://your-backend.onrender.com'`
   Example (Windows PowerShell): `$env:VITE_API_URL='https://your-backend.onrender.com'`
4. `npm run dev`

## Deploy
- Backend: Render (use root directory `backend`, start command `npm start`)
- Frontend: Vercel (use `frontend` directory`)
