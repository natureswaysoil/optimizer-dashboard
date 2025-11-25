# API Integration Setup Guide

This guide explains how to connect the dashboard to the real Amazon PPC Optimizer API.

## Current Status

✅ **Dashboard**: Deployed to Vercel with enhanced metrics display  
✅ **API Code**: FastAPI wrapper exists in `/optimizer/api.py`  
⏳ **API Deployment**: Needs to be deployed to Google Cloud Run  
⏳ **Environment Config**: Needs API URL after deployment  

## Architecture

```
┌─────────────────┐
│   Dashboard     │  ← Deployed to Vercel
│  (Next.js App)  │     https://dashboard-7f5ijb2wy-james...vercel.app
└────────┬────────┘
         │
         │ HTTP/REST
         │
         ▼
┌─────────────────┐
│   API Server    │  ← Deploy to Google Cloud Run
│   (FastAPI)     │     Will get URL: https://ppc-optimizer-api-...run.app
└────────┬────────┘
         │
         │ Amazon Ads API
         │
         ▼
┌─────────────────┐
│  Amazon Ads API │
│   (External)    │
└─────────────────┘
```

## Step 1: Test API Locally (Optional)

```bash
# Navigate to optimizer directory
cd /workspaces/optimizer-dashboard/optimizer

# Set environment variables
export AMAZON_CLIENT_ID="amzn1.application-oa2-client.xxxxx"
export AMAZON_CLIENT_SECRET="your-client-secret"
export AMAZON_REFRESH_TOKEN="Atzr|IwEB..."
export AMAZON_PROFILE_ID="1780498399290938"
export PPC_CONFIG_PATH="ppc_config.yaml"

# Install dependencies
pip install -r requirements.txt

# Start the API server
python api.py
```

The API will run at `http://localhost:8080`. Test it:

```bash
# Health check
curl http://localhost:8080/health

# Get dashboard data
curl "http://localhost:8080/api/dashboard?profileId=YOUR_PROFILE_ID"

# Verify connection
curl "http://localhost:8080/api/verify-connection?profileId=YOUR_PROFILE_ID"
```

## Step 2: Deploy API to Google Cloud Run

### Prerequisites

1. **Google Cloud Project**: Create one at https://console.cloud.google.com
2. **gcloud CLI**: Install from https://cloud.google.com/sdk/docs/install
3. **Amazon Ads API Credentials**: Get from Amazon Advertising Console

### Deployment Steps

```bash
# 1. Set your Google Cloud project
export GOOGLE_CLOUD_PROJECT=your-project-id

# 2. Authenticate with Google Cloud
gcloud auth login

# 3. Run the deployment script
cd /workspaces/optimizer-dashboard/optimizer
chmod +x deploy-api.sh
./deploy-api.sh
```

The script will:
- Enable required Google Cloud APIs
- Build a Docker container
- Deploy to Cloud Run
- Return your API URL

### Set Environment Variables in Cloud Run

After deployment, configure the API with your Amazon credentials:

```bash
gcloud run services update ppc-optimizer-api \
  --region us-central1 \
  --set-env-vars \
AMAZON_CLIENT_ID=amzn1.application-oa2-client.xxxxx,\
AMAZON_CLIENT_SECRET=your-secret,\
AMAZON_REFRESH_TOKEN=Atzr|IwEB...,\
AMAZON_PROFILE_ID=1780498399290938,\
PPC_CONFIG_PATH=/app/ppc_config.yaml
```

**Using Secret Manager (Recommended for Production):**

```bash
# Create secrets in Secret Manager
echo -n "your-client-id" | gcloud secrets create amazon-client-id --data-file=-
echo -n "your-client-secret" | gcloud secrets create amazon-client-secret --data-file=-
echo -n "your-refresh-token" | gcloud secrets create amazon-refresh-token --data-file=-

# Update Cloud Run to use secrets
gcloud run services update ppc-optimizer-api \
  --region us-central1 \
  --update-secrets \
AMAZON_CLIENT_ID=amazon-client-id:latest,\
AMAZON_CLIENT_SECRET=amazon-client-secret:latest,\
AMAZON_REFRESH_TOKEN=amazon-refresh-token:latest
```

### Get Your API URL

```bash
gcloud run services describe ppc-optimizer-api \
  --region us-central1 \
  --format='value(status.url)'
```

Example output: `https://ppc-optimizer-api-abc123-uc.a.run.app`

## Step 3: Update Dashboard Configuration

### Update Local Environment

```bash
cd /workspaces/optimizer-dashboard/optimizer/dashboard

# Edit .env.local
nano .env.local
```

Update to:
```bash
NEXT_PUBLIC_API_URL=https://ppc-optimizer-api-abc123-uc.a.run.app/api
NEXT_PUBLIC_PROFILE_ID=1780498399290938
```

### Update Vercel Environment Variables

```bash
# Add/update environment variable in Vercel
vercel env add NEXT_PUBLIC_API_URL production
# When prompted, enter: https://ppc-optimizer-api-abc123-uc.a.run.app/api

vercel env add NEXT_PUBLIC_PROFILE_ID production
# When prompted, enter: 1780498399290938
```

Or via Vercel Dashboard:
1. Go to https://vercel.com/dashboard
2. Select your project
3. Go to Settings → Environment Variables
4. Add/update `NEXT_PUBLIC_API_URL` and `NEXT_PUBLIC_PROFILE_ID`

## Step 4: Redeploy Dashboard

```bash
cd /workspaces/optimizer-dashboard/optimizer/dashboard

# Deploy to production
vercel --prod
```

Your dashboard will now connect to the real API!

## Verification

### Test the Complete Flow

1. **API Health Check:**
   ```bash
   curl https://your-api-url.run.app/health
   ```

2. **API Dashboard Endpoint:**
   ```bash
   curl "https://your-api-url.run.app/api/dashboard?profileId=YOUR_PROFILE_ID"
   ```

3. **Dashboard:**
   - Open your Vercel URL in a browser
   - Check browser console (F12) for API calls
   - Verify real data is displayed (not mock data)

### Monitor API Logs

```bash
# View Cloud Run logs
gcloud run logs read \
  --service ppc-optimizer-api \
  --region us-central1 \
  --limit 50

# Follow logs in real-time
gcloud run logs tail \
  --service ppc-optimizer-api \
  --region us-central1
```

## Troubleshooting

### Dashboard Shows Mock Data

**Check:**
1. `NEXT_PUBLIC_API_URL` is set correctly in Vercel
2. API URL doesn't contain "your-cloud-function-url"
3. Browser console shows API requests (F12 → Network tab)

**Fix:**
```bash
vercel env add NEXT_PUBLIC_API_URL production
vercel --prod
```

### API Returns 500 Error

**Check:**
1. Environment variables are set in Cloud Run
2. Amazon Ads API credentials are valid
3. `ppc_config.yaml` exists in container

**Fix:**
```bash
# Check current environment variables
gcloud run services describe ppc-optimizer-api --region us-central1

# Update environment variables
gcloud run services update ppc-optimizer-api \
  --region us-central1 \
  --set-env-vars AMAZON_CLIENT_ID=...,AMAZON_CLIENT_SECRET=...,AMAZON_REFRESH_TOKEN=...
```

### CORS Errors

The API has CORS enabled for all origins by default. For production, update `api.py`:

```python
app.add_middleware(
    CORSMiddleware,
    allow_origins=["https://your-dashboard-domain.vercel.app"],  # Specific domain
    allow_credentials=True,
    allow_methods=["*"],
    allow_headers=["*"],
)
```

### Connection Timeout

**Check:**
1. Profile ID is correct
2. Amazon Ads API is accessible
3. API timeout settings in Cloud Run

**Fix:**
```bash
# Increase timeout (default is 300 seconds)
gcloud run services update ppc-optimizer-api \
  --region us-central1 \
  --timeout 600
```

## Cost Estimates

### Google Cloud Run (Free Tier Included)

- **Free tier**: 2 million requests/month, 360,000 GB-seconds memory
- **Typical cost**: $0-5/month for small projects
- **Pricing**: https://cloud.google.com/run/pricing

### Vercel (Dashboard Hosting)

- **Hobby Plan**: Free for personal projects
- **Pro Plan**: $20/month for production use
- **Pricing**: https://vercel.com/pricing

## Next Steps

1. ✅ Deploy API to Google Cloud Run
2. ✅ Configure environment variables
3. ✅ Update dashboard environment variables
4. ✅ Redeploy dashboard
5. ⏭️ Set up monitoring and alerts
6. ⏭️ Configure automated optimization schedules
7. ⏭️ Add custom optimization rules

## Support

- **API Documentation**: `/optimizer/API_README.md`
- **Dashboard Documentation**: `/optimizer/dashboard/README.md`
- **Deployment Guide**: `/optimizer/dashboard/DEPLOYMENT.md`
- **Cloud Run Docs**: https://cloud.google.com/run/docs
- **Amazon Ads API**: https://advertising.amazon.com/API/docs

## Security Best Practices

1. ✅ Use Google Secret Manager for credentials
2. ✅ Enable Cloud Run authentication for production
3. ✅ Restrict CORS to specific domains
4. ✅ Use HTTPS only (enforced by Cloud Run)
5. ✅ Regularly rotate API credentials
6. ✅ Monitor API usage and set budget alerts
7. ✅ Use IAM roles for service-to-service auth
