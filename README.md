
# Mercy Network — Ready Web (Node + Static Frontend)

Single project that serves the web UI and API together.

## Run locally
```
cd server
cp .env.example .env   # optional
npm install
npm start
```
Open http://localhost:3000

## Deploy
- Copy **server** folder to your server
- Run the same commands
- Optional: put Nginx in front for HTTPS

Endpoints:
- POST /api/submit
- GET  /api/search?familyId=001
- GET  /api/export
