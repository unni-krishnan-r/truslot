# TruSlot on Vercel

1. Push the contents of this folder to the **root** of your GitHub repository. Do not upload the outer folder as an extra level.
2. Vercel Project Settings > Build and Deployment: Root Directory = repository root; Framework Preset = Other. Remove any incorrect Output Directory override.
3. In Vercel Environment Variables add `DATABASE_URL` (persistent PostgreSQL connection URL) and `SECRET_KEY` (a long random secret). Add Firebase variables only if your app actually uses them. Do not commit .env.
4. Redeploy. Check the deployment's Functions and Runtime Logs if it fails.
5. SQLite on Vercel is not durable for user data. The included SQLite DB is intentionally excluded. The app creates missing database tables at cold start, but does not migrate existing schemas or seed demo parking zones in serverless execution.

Note: This is a minimal routing/deployment patch, not a fully tested production release.
