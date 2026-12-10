# Deployment guide

Full deployment steps live in the README section 'Deploying (Netlify + Render + Neon)'. This file records the deployment architecture decision:

- Netlify serves the static frontend from public/ and proxies /api/* and /uploads/* to the Render backend so the site behaves as one origin.
- Render hosts the existing Express server unchanged (PORT, DATABASE_URL, SESSION_SECRET from the environment; secure SameSite=Lax cookies; trust proxy already configured).
- Neon hosts the production PostgreSQL database; schema and seed are loaded once via npm run db:init and npm run db:seed.
- No application features or routes were changed for this deployment path.
