# Student Management - Mini Project

## Overview
Simple CRUD application to manage students using:
- Frontend: HTML / CSS / Vanilla JavaScript
- Backend: Node.js (Express)
- Database: MySQL

## Files
- `server.js` - Express server + API endpoints
- `package.json` - Node dependencies
- `.env.example` - Example environment variables
- `db.sql` - SQL to create database, table, and sample data
- `public/` - Frontend files (index.html, styles.css, app.js)

## Setup (local)
1. Ensure you have Node.js and MySQL installed.
2. Create the database and sample table:
   - Open your MySQL client and run the SQL in `db.sql` (or run `mysql -u root -p < db.sql`).
3. Copy `.env.example` to `.env` and update the DB credentials.
4. Install dependencies:
   ```
   npm install
   ```
5. Start the server:
   ```
   npm start
   ```
6. Open http://localhost:3000 in your browser.

## Notes
- This is a minimal example intended for learning. For production, add validation, authentication, prepared statements handling, input sanitization, and HTTPS.
