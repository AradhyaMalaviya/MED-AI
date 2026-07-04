# Google Cloud Run Deployment Plan

This plan guides you through deploying the **MediCare AI** Flask application to **Google Cloud Run**. Because Google Cloud Run scales to zero when idle, hosting here will fall under GCP's **Always Free Tier** limits for hobby/low-traffic use.

---

## Prerequisites

Before starting, ensure you have:
1. A **Google Cloud Platform (GCP)** account.
2. The **Google Cloud CLI (`gcloud`)** installed on your local machine.
3. A billing account active in GCP (necessary to use Cloud Run, though usage within free limits is $0).

---

## Step-by-Step Implementation

### Step 1: Initialize and Authenticate gcloud
Authenticate the CLI and set up your project context.

```powershell
# 1. Login to your Google account
gcloud auth login

# 2. List projects to find your target project ID
gcloud projects list

# 3. Set the target project ID (replace YOUR_PROJECT_ID)
gcloud config set project YOUR_PROJECT_ID
```

---

### Step 2: Enable Required GCP APIs
Enable Cloud Run, Artifact Registry, and Cloud Build APIs.

```powershell
gcloud services enable run.googleapis.com \
                       artifactregistry.googleapis.com \
                       cloudbuild.googleapis.com
```

---

### Step 3: Create an Artifact Registry Repository
Create a Docker repository to store your container image. We will use the `us-central1` region as it is eligible for the Always Free Tier.

```powershell
gcloud artifacts repositories create medicare-repo \
    --repository-format=docker \
    --location=us-central1 \
    --description="MediCare AI Docker Repository"
```

---

### Step 4: Build and Push Using Google Cloud Build
Instead of building the image locally and uploading a massive file, we will use **Google Cloud Build** to build the container directly on Google Cloud. This is much faster and doesn't require Docker running locally.

Run this command from the directory containing your `Dockerfile`:
`Personalized Healthcare & Medicine Recommendation System (Data ScienceML based)/medicare/medicare/`

```powershell
gcloud builds submit --tag us-central1-docker.pkg.dev/YOUR_PROJECT_ID/medicare-repo/medicare-ai:latest
```

---

### Step 5: Deploy to Google Cloud Run
Deploy the container with settings optimized for the free tier (scaling down to 0 instances when idle).

```powershell
gcloud run deploy medicare-service \
    --image=us-central1-docker.pkg.dev/YOUR_PROJECT_ID/medicare-repo/medicare-ai:latest \
    --region=us-central1 \
    --platform=managed \
    --allow-unauthenticated \
    --min-instances=0 \
    --max-instances=2 \
    --port=5000 \
    --set-env-vars="DEBUG=false,ALLOWED_ORIGINS=*"
```

> [!TIP]
> * `--min-instances=0` ensures that the service scales down to zero when there is no traffic, preventing you from incurring charges when idle.
> * `--allow-unauthenticated` makes the application publicly accessible.
> * `--set-env-vars` injects your production variables. You can update `ALLOWED_ORIGINS` to your final domain once Cloud Run assigns you a URL.

---

## Verification Plan

Once the deployment completes, `gcloud` will output a Service URL (e.g., `https://medicare-service-xxxxxx-uc.a.run.app`).

### Manual Verification
1. **Health Check:** Visit the `/health` endpoint in your browser:
   `https://medicare-service-xxxxxx-uc.a.run.app/health`
   It should return:
   ```json
   {
     "status": "healthy"
   }
   ```
2. **Web UI:** Visit the root URL to verify the UI loads and matches local templates.
3. **ML Predictions:** Perform a test prediction in the interface to confirm that the `.pkl` model files loaded correctly and predictions return results.
