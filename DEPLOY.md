# Deploy Guide — Static Site on Render (Docker)

This is a plain static HTML/CSS/JS site (no build step, no `package.json`). It is served in production by nginx inside a small Docker image.

## Prerequisites
- A [Render](https://render.com) account (free to sign up)
- This repository pushed to GitHub/GitLab
- Docker installed locally (optional, only for local testing)

## Option A: One-click via Render Blueprint (fastest)

1. Push this repo (including `render.yaml`) to GitHub.
2. Go to https://dashboard.render.com/blueprints and click **New Blueprint Instance**.
3. Select this repository. Render will read `render.yaml` and provision the `static-site` web service automatically, using the Dockerfile.
4. Click **Apply** — Render builds the image and deploys it. Your site will be live at the generated `*.onrender.com` URL within a couple minutes.

That's it — no extra commands needed for Option A.

## Option B: Manual Render Web Service

1. Go to https://dashboard.render.com → **New** → **Web Service**.
2. Connect your Git repository.
3. Set:
   - **Runtime**: Docker
   - **Dockerfile Path**: `./Dockerfile`
   - **Health Check Path**: `/healthz`
   - **Plan**: Starter (or Free, if available)
4. Click **Create Web Service**. Render builds and deploys automatically on every push to `main`.

## Test Locally Before Deploying (3 commands)

```bash
docker build -t static-site:local .
docker run -d --name static-site -p 8080:8080 static-site:local
curl -f http://localhost:8080/healthz
```

Then open http://localhost:8080 in your browser. Stop it with:

```bash
docker stop static-site && docker rm static-site
```

## Enabling Auto-Deploy from GitHub Actions (optional)

1. In Render, go to your service → **Settings** → **Deploy Hook**, copy the URL.
2. In GitHub, go to your repo → **Settings** → **Secrets and variables** → **Actions**.
3. Add a new secret named `RENDER_DEPLOY_HOOK_URL` with the copied value.
4. Every push to `main` will now run CI (build + smoke test) and trigger a Render deploy automatically via `.github/workflows/deploy.yml`.

## Environment Variables

See `.env.example`. This static site requires none for the app itself; `TZ` is optional and only affects container log timestamps.

## Troubleshooting

- **Health check failing on Render**: confirm `Health Check Path` is set to `/healthz` and the service is listening on port `8080` (already configured in `nginx.conf`/Dockerfile).
- **404 on refresh for a page**: all `.html` pages are served directly; unmatched paths fall back to `index.html` (see `error_page 404` in `nginx.conf`).
- **Build fails**: ensure no `node_modules` or `package.json` was accidentally committed — this project intentionally has no build step.