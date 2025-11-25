# Quick Start: Deploy with Google Secret Manager

This guide shows how to deploy the API using Google Secret Manager for secure credential storage.

## Prerequisites

- Google Cloud Project
- `gcloud` CLI installed and authenticated
- Amazon Ads API credentials

## Step 1: Setup Secret Manager (One-time)

```bash
cd /workspaces/optimizer-dashboard/optimizer

# Set your project
export GOOGLE_CLOUD_PROJECT=nature-way-soil

# Run the setup script
./setup-secrets.sh
```

The script will prompt you for:
- Amazon Client ID
- Amazon Client Secret  
- Amazon Refresh Token
- Amazon Profile ID

All credentials will be stored encrypted in Google Secret Manager as a single JSON secret named `amazon-ads-credentials`.

## Step 2: Deploy API to Cloud Run

```bash
# Deploy using the automated script
./deploy-api.sh
```

The deployment will:
1. Check that secrets exist in Secret Manager
2. Build Docker container
3. Deploy to Cloud Run with secret mounting
4. Return your API URL

**Example output:**
```
API URL: https://ppc-optimizer-api-abc123-uc.a.run.app
```

## Step 3: Update Dashboard

```bash
cd dashboard

# Add the API URL to Vercel
vercel env add NEXT_PUBLIC_API_URL production
# Enter: https://ppc-optimizer-api-abc123-uc.a.run.app/api

vercel env add NEXT_PUBLIC_PROFILE_ID production
# Enter: 1780498399290938

# Redeploy
vercel --prod
```

## Step 4: Verify

Test the API:
```bash
API_URL="https://ppc-optimizer-api-abc123-uc.a.run.app"

# Health check
curl $API_URL/health

# Connection test
curl "$API_URL/api/verify-connection?profileId=1780498399290938"

# Dashboard data
curl "$API_URL/api/dashboard?profileId=1780498399290938"
```

Check the dashboard at your Vercel URL - it should now show real data instead of mock data.

## How It Works

### Secret Manager Flow

```
1. Credentials stored in Secret Manager
   ↓
2. Cloud Build mounts secret as environment variable
   ↓
3. API startup loads credentials from AMAZON_ADS_CREDENTIALS
   ↓
4. Credentials set in environment for optimizer to use
   ↓
5. API connects to Amazon Ads API
```

### Secret Structure

The `amazon-ads-credentials` secret contains JSON:
```json
{
  "client_id": "amzn1.application-oa2-client.xxxxx",
  "client_secret": "your-client-secret",
  "refresh_token": "Atzr|IwEB...",
  "profile_id": "1780498399290938"
}
```

### Cloud Run Configuration

The deployed Cloud Run service:
- Mounts secret `amazon-ads-credentials` as env var `AMAZON_ADS_CREDENTIALS`
- API automatically parses JSON and sets individual env vars
- No manual environment variable configuration needed

## Managing Secrets

### View Secret

```bash
gcloud secrets versions access latest --secret=amazon-ads-credentials
```

### Update Secret

```bash
# Method 1: Re-run setup script
./setup-secrets.sh

# Method 2: Manual update
cat > credentials.json <<EOF
{
  "client_id": "new-client-id",
  "client_secret": "new-secret",
  "refresh_token": "new-token",
  "profile_id": "1780498399290938"
}
EOF

gcloud secrets versions add amazon-ads-credentials --data-file=credentials.json
rm credentials.json
```

### Redeploy After Secret Update

Cloud Run automatically uses the latest secret version, but you may need to force a new revision:

```bash
gcloud run services update ppc-optimizer-api \
  --region us-central1 \
  --update-secrets AMAZON_ADS_CREDENTIALS=amazon-ads-credentials:latest
```

### Delete Secret

```bash
gcloud secrets delete amazon-ads-credentials
```

## Troubleshooting

### Secret Not Found

**Error**: `⚠ Warning: Secret 'amazon-ads-credentials' not found`

**Solution**: Run `./setup-secrets.sh` first

### Permission Denied

**Error**: `Permission denied accessing secret`

**Solution**: Grant IAM permissions
```bash
gcloud secrets add-iam-policy-binding amazon-ads-credentials \
  --member="serviceAccount:PROJECT_ID@appspot.gserviceaccount.com" \
  --role="roles/secretmanager.secretAccessor"
```

### API Returns 500 on Startup

**Check logs**:
```bash
gcloud run logs read --service ppc-optimizer-api --region us-central1 --limit 50
```

Look for:
- `✓ Credentials loaded from Secret Manager` (good)
- `⚠ No credentials found` (bad - check secret exists and IAM)

### Wrong Credentials

If you need to update credentials:
1. Run `./setup-secrets.sh` again with new values
2. Force Cloud Run to restart:
   ```bash
   gcloud run services update ppc-optimizer-api --region us-central1
   ```

## Alternative: Environment Variables (Not Recommended)

If you prefer not to use Secret Manager, you can set environment variables directly:

```bash
gcloud run services update ppc-optimizer-api \
  --region us-central1 \
  --set-env-vars \
AMAZON_CLIENT_ID=your-client-id,\
AMAZON_CLIENT_SECRET=your-secret,\
AMAZON_REFRESH_TOKEN=your-token,\
AMAZON_PROFILE_ID=1780498399290938
```

**Note**: This is less secure as credentials are visible in Cloud Run configuration.

## Cost

Google Secret Manager pricing:
- **Free tier**: 6 active secret versions, 10,000 access operations per month
- **Paid**: $0.06 per secret version per month, $0.03 per 10,000 access operations
- **Typical cost**: < $1/month for this use case

## Security Best Practices

✅ **DO**:
- Use Secret Manager for all production deployments
- Rotate credentials regularly
- Use IAM to control access
- Enable secret version tracking
- Set up audit logging

❌ **DON'T**:
- Store credentials in code
- Use environment variables for sensitive data
- Share credentials in plaintext
- Use same credentials for dev/prod

## Next Steps

1. ✅ Deploy API with secrets
2. ⏭️ Configure automatic optimization schedules
3. ⏭️ Set up monitoring and alerts
4. ⏭️ Add custom optimization rules
5. ⏭️ Configure backup and disaster recovery

---

**Quick Commands Reference:**

```bash
# Setup secrets (one-time)
./setup-secrets.sh

# Deploy API
./deploy-api.sh

# View logs
gcloud run logs tail --service ppc-optimizer-api --region us-central1

# Get API URL
gcloud run services describe ppc-optimizer-api --region us-central1 --format='value(status.url)'

# Update dashboard
cd dashboard && vercel env add NEXT_PUBLIC_API_URL production && vercel --prod
```
