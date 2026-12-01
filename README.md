# SPENZA Recruitment Management System

## Start locally

```powershell
npm install
npm start
```

Open http://localhost:3000.

## Demo admin access

- Email: `admin@spenza.co.ke`
- Password: `Admin123!`

Change or remove demo credentials before deployment.

## MySQL setup

1. Create and seed the database with `database/schema.sql`.
2. Optionally run `database/seed.sql`.
3. Configure the database values in `.env`.
4. Restart the server.

The public website includes a temporary in-memory fallback so it can be previewed before MySQL is available. Production submissions must use MySQL and secure private document storage.
