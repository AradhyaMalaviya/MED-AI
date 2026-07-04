# 🚀 MediCare AI — Deployment & Docker Guide

## The Big Picture

Your project is a **Python Flask backend** that serves an ML model (scikit-learn `.pkl` files) with server-side rendering (Jinja2 templates). This architecture has specific implications for where and how you can host it.

---

## ⚠️ Can You Host This on Vercel?

**Short answer: Not directly, and not recommended.**

> [!CAUTION]
> Vercel is designed for **frontend frameworks** (Next.js, React, Vite) and **serverless functions**. Your MediCare AI app has fundamental incompatibilities with Vercel's architecture.

### Why Vercel Won't Work Well

| Constraint | Your App | Vercel's Limit |
|---|---|---|
| **Runtime** | Python Flask (long-running server) | Serverless functions (cold starts, max 10s–60s timeout) |
| **Model files** | `best_model.pkl` is **~2.4 MB**, loaded into memory at startup | Serverless functions have **250 MB** deployment size limit and **cold start** on every invocation — the model must reload each time |
| **Server type** | Persistent process (`gunicorn` with workers) | Stateless, ephemeral function invocations |
| **Templates** | Jinja2 server-side rendering | Expects static HTML or a JS framework |
| **Dependencies** | `scikit-learn`, `numpy`, `pandas` (~200+ MB installed) | These bloat the serverless bundle massively, causing slow cold starts (5–15 seconds per request) |

### What Would Break on Vercel

1. **Cold starts**: Every request could take 5–15 seconds because Python + scikit-learn + numpy + pandas must reload from scratch
2. **Timeouts**: Prediction requests could exceed Vercel's function timeout
3. **No persistent state**: Your in-memory `metrics` dict resets on every invocation
4. **Gunicorn doesn't work**: Vercel doesn't run a persistent server process

---

## ✅ Recommended Hosting Platforms (Best → Good)

### Option 1: 🥇 Railway (Best Fit — Easiest)

Railway is the **closest thing to "Vercel but for backends"**. It runs your Docker container or auto-detects Python.

**Steps:**

```bash
# 1. Install Railway CLI
npm install -g @railway/cli

# 2. Login
railway login

# 3. Navigate to your app directory
cd "Personalized Healthcare & Medicine Recommendation System (Data ScienceML based)/medicare/medicare"

# 4. Initialize and deploy
railway init
railway up
```

Railway will auto-detect your `Dockerfile` and deploy it. That's it.

**Configuration on Railway Dashboard:**
- Set environment variables from your `.env.example`
- Railway auto-assigns a public URL (e.g., `medicare-ai.up.railway.app`)

| Feature | Details |
|---|---|
| **Pricing** | Free tier: $5/month credit (enough for hobby) |
| **Docker support** | ✅ Native |
| **Custom domains** | ✅ Free |
| **Auto-deploy from GitHub** | ✅ Yes |
| **Persistent server** | ✅ Yes (no cold starts) |


## 🐳 Why Docker is Important for This Project

Your project already has a well-configured `Dockerfile` and `docker-compose.yml` (located in `Personalized Healthcare & Medicine Recommendation System (Data ScienceML based)/medicare/medicare/`). Here's why Docker is critical:

### 1. 📦 Dependency Isolation ("It Works On My Machine" Problem)

Your app depends on specific versions of heavy libraries:

```
scikit-learn==1.8.0
numpy==2.4.6
pandas==3.0.3
```

These libraries have **C extensions** that compile differently on Windows vs Linux vs macOS. Docker guarantees the same Linux environment everywhere — your laptop, CI, and production all run the identical container.

### 2. 🧠 ML Model Compatibility

The `app.py` has a `patch_sklearn_pickle_compatibility()` function — this exists because `.pkl` model files are **sensitive to the exact scikit-learn version**. Docker locks down the Python and scikit-learn versions so the model always loads correctly.

### 3. 🔒 Reproducible Deployments

The `Dockerfile` does exactly the right things:

```dockerfile
FROM python:3.11-slim          # Locked Python version
COPY requirements.txt .         # Install deps first (Docker layer caching)
RUN pip install ... -r requirements.txt
COPY . .                        # Then copy app code
CMD ["sh", "-c", "gunicorn ..."] # Production server, not Flask dev server
```

This means every deployment is **identical** — no surprises.

### 4. 🏥 Health Checks

The Dockerfile includes a `HEALTHCHECK` that pings `/health` every 30 seconds. This is used by:
- **Docker itself** to restart unhealthy containers
- **Cloud platforms** (Railway, Cloud Run, Fly.io) to route traffic only to healthy instances
- **The CI pipeline** (`.github/workflows/ci.yml`) already validates the Docker build on every push

### 5. 🔄 CI/CD Pipeline Integration

The existing CI pipeline already has a `docker-build` job:

```yaml
docker-build:
  name: Docker build
  needs: [lint, test]
  steps:
    - run: docker build -t medicare-ai .
```

This ensures every code change produces a valid container before deployment.

### 6. 🖥️ Local Development Parity

Anyone can run the entire app with one command:

```bash
docker compose up
```

No need to install Python 3.11, create a virtualenv, or worry about OS-specific library issues.

---

## 📊 Platform Comparison Summary

| Feature | Railway | Render | Fly.io | Cloud Run | Vercel |
|---|---|---|---|---|---|
| **Docker support** | ✅ | ✅ | ✅ | ✅ | ❌ |
| **Python backend** | ✅ | ✅ | ✅ | ✅ | ⚠️ Serverless only |
| **ML model files** | ✅ | ✅ | ✅ | ✅ | ❌ Cold starts |
| **Always-on server** | ✅ | ⚠️ Paid | ✅ | ⚠️ Auto-scale | ❌ |
| **Free tier** | $5 credit | ✅ (sleeps) | ✅ (limited) | ✅ (limited) | ✅ |
| **Custom domain** | ✅ | ✅ | ✅ | ✅ | ✅ |
| **GitHub auto-deploy** | ✅ | ✅ | ✅ | ✅ | ✅ |
| **Setup complexity** | 🟢 Easy | 🟢 Easy | 🟡 Medium | 🟡 Medium | 🔴 Not suitable |
| **Best for** | Hobby/MVP | Hobby/Startup | Global edge | Production | ❌ Wrong fit |

---

## 🎯 Recommendation

> [!IMPORTANT]
> **Use Railway for the fastest, zero-hassle deployment.** It's literally `railway up` from your project directory and your app is live with a public URL. Docker is auto-detected and built for you.

If you need **production scale** later, migrate to **Google Cloud Run** — your Docker setup is already 100% compatible.

---

## 🛠️ Pre-Deployment Checklist

Before deploying to any platform, make sure:

- [x] Your `.pkl` model files (`best_model.pkl`, `disease_encoder.pkl`) are **committed to Git** ~~(currently in `.gitignore` — you'll need to either include them or use Git LFS)~~ ✅ Removed `*.pkl` from `.gitignore`; models are <3 MB total
- [x] Copy `.env.example` to `.env` and set `DEBUG=false` ✅ Created `.env` with `DEBUG=false`
- [ ] Set `ALLOWED_ORIGINS` to your production domain (currently `*` — wide open) ⚠️ Left as `*` — **update to your domain before going live**
- [ ] Test locally with `docker compose up` to verify everything works in the container
- [x] Ensure the `medicine_db.json` file is committed ✅ Already tracked in Git

> [!NOTE]
> ~~Your `.gitignore` excludes `*.pkl` files.~~ **Resolved** — `*.pkl` has been removed from both the root and local `.gitignore` files (commit `a947612`). The model files are now committed directly since they're under 3 MB total.
> If models grow past 100 MB in the future, switch to **Git LFS**: `git lfs track "*.pkl"` then commit.

---

## ✅ Docker Connection Verification (Tested 2026-07-04)

The following was verified locally:

| Check | Status | Details |
|---|---|---|
| Docker Engine | ✅ Installed | v29.5.3 |
| Docker Compose | ✅ Installed | v5.1.4 |
| Docker Daemon | ✅ Running | Docker Desktop |
| Image Build | ✅ Success | `medicare-ai:latest` — 724 MB |
| Container | ✅ Running | `medicare_ai_web` — healthy |
| Model Loading | ✅ Loaded | `best_model.pkl`, `disease_encoder.pkl`, `medicine_db.json` |
| Health Endpoint | ✅ HTTP 200 | `/health` → `"status": "healthy"` |
| Prediction API | ✅ Working | `/predict` → 83.52% confidence prediction |
| Gunicorn | ✅ Running | 2 workers, 2 threads, production-ready |
| Health Checks | ✅ Passing | Docker HEALTHCHECK reports `(healthy)` |
