# DarkRed MediaFire Vault (Render Deployment)

Standalone MediaFire File Hosting Website connected to DarkRed Terminal via `DARKRED_DB_URL`.

## Deploy on Render
1. Push this folder to a GitHub repository (or deploy Blueprint via `render.yaml`).
2. In Render (**New Web Service**):
   - **Build Command**: `npm install`
   - **Start Command**: `npm start`
   - **Health Check Path**: `/api/health`
3. Set Environment Variables on Render:
   - `SITE_NAME` = `DarkRed MediaFire Vault`
   - `DARKRED_HOSTED_URL` = `http://localhost:3000`
   - `DARKRED_DB_URL` = `darkred+srv://khmermoon2009_db_user:gnogMLFHgSEDcwgq@cluster0.darkred-terminal.net/enterprise_db?retryWrites=true&w=majority`

## Run Locally / Termux
```bash
npm install
npm start
```
Open `http://localhost:10000`.
