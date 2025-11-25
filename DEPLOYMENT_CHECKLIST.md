# Deployment Checklist

Quick reference for deploying the Amazon PPC Optimizer Dashboard with API integration.

## ✅ Completed

- [x] Dashboard code created (Next.js + TypeScript + Tailwind)
- [x] Enhanced metrics display (13+ data points)
- [x] API wrapper created (FastAPI)
- [x] Docker configuration ready
- [x] Cloud Build configuration ready
- [x] Deployment scripts created
- [x] Documentation complete
- [x] Dashboard deployed to Vercel
- [x] Git repository initialized

**Dashboard URL**: https://dashboard-7f5ijb2wy-james-projects-5e9a58a0.vercel.app

## ⏳ Pending Deployment

### 1. Deploy API to Google Cloud Run

**Status**: Ready to deploy  
**Location**: `/optimizer/`  
**Files**: `api.py`, `Dockerfile`, `cloudbuild.yaml`, `deploy-api.sh`

**Steps**:
```bash
cd /workspaces/optimizer-dashboard/optimizer

# Set project
export GOOGLE_CLOUD_PROJECT=your-project-id

# Deploy
./deploy-api.sh
```

**After deployment**:
- Get API URL: `gcloud run services describe ppc-optimizer-api --region us-central1 --format='value(status.url)'`
- Example: `https://ppc-optimizer-api-abc123-uc.a.run.app`

### 2. Configure API Environment Variables

**Required Variables**:
- `AMAZON_CLIENT_ID` - From Amazon Advertising Console
- `AMAZON_CLIENT_SECRET` - From Amazon Advertising Console  
- `AMAZON_REFRESH_TOKEN` - From Amazon Advertising Console
- `AMAZON_PROFILE_ID` - Your Amazon Ads profile ID
- `PPC_CONFIG_PATH` - `/app/ppc_config.yaml` (default)

**Set via CLI**:
```bash
gcloud run services update ppc-optimizer-api \
  --region us-central1 \
  --set-env-vars \
AMAZON_CLIENT_ID=amzn1.application-oa2-client.xxxxx,\
AMAZON_CLIENT_SECRET=your-secret,\
AMAZON_REFRESH_TOKEN=Atzr|IwEB...,\
AMAZON_PROFILE_ID=1780498399290938
```

**Or use Secret Manager** (recommended for production):
```bash
# Create secrets
echo -n "your-client-id" | gcloud secrets create amazon-client-id --data-file=-
echo -n "your-client-secret" | gcloud secrets create amazon-client-secret --data-file=-
echo -n "your-refresh-token" | gcloud secrets create amazon-refresh-token --data-file=-

# Update service
gcloud run services update ppc-optimizer-api \
  --region us-central1 \
  --update-secrets \
AMAZON_CLIENT_ID=amazon-client-id:latest,\
AMAZON_CLIENT_SECRET=amazon-client-secret:latest,\
AMAZON_REFRESH_TOKEN=amazon-refresh-token:latest
```

### 3. Update Dashboard Environment Variables

**Update Vercel**:
```bash
cd /workspaces/optimizer-dashboard/optimizer/dashboard

# Add API URL
vercel env add NEXT_PUBLIC_API_URL production
# Enter: https://ppc-optimizer-api-abc123-uc.a.run.app/api

# Add Profile ID
vercel env add NEXT_PUBLIC_PROFILE_ID production
# Enter: 1780498399290938

# Redeploy
vercel --prod
```

**Or via Vercel Dashboard**:
1. Go to https://vercel.com/dashboard
2. Select project: `dashboard`
3. Settings → Environment Variables
4. Add:
   - Name: `NEXT_PUBLIC_API_URL`
   - Value: `https://your-api-url.run.app/api`
   - Environment: Production
5. Add:
   - Name: `NEXT_PUBLIC_PROFILE_ID`
   - Value: `1780498399290938`
   - Environment: Production
6. Redeploy from Deployments tab

### 4. Verify Integration

**Test API**:
```bash
# Health check
curl https://your-api-url.run.app/health

# Dashboard endpoint
curl "https://your-api-url.run.app/api/dashboard?profileId=YOUR_PROFILE_ID"

# Connection verification
curl "https://your-api-url.run.app/api/verify-connection?profileId=YOUR_PROFILE_ID"
```

**Test Dashboard**:
1. Open dashboard URL in browser
2. Open browser console (F12)
3. Look for API requests in Network tab
4. Verify no "mock data" messages in console
5. Check that campaign data is real (not mock values)

## 📋 Quick Reference

### Project Structure

```
optimizer-dashboard/
├── optimizer/
│   ├── api.py                 # FastAPI server
│   ├── main                   # Core optimizer script
│   ├── requirements.txt       # Python dependencies
│   ├── Dockerfile             # Container config
│   ├── cloudbuild.yaml        # Cloud Build config
│   ├── deploy-api.sh          # Deployment script (executable)
│   ├── ppc_config.yaml        # Optimizer configuration
│   ├── API_README.md          # API documentation
│   └── dashboard/
│       ├── app/
│       │   ├── page.tsx       # Main dashboard (enhanced)
│       │   ├── layout.tsx     # Root layout
│       │   └── globals.css    # Global styles
│       ├── components/
│       │   ├── MetricCard.tsx
│       │   ├── CampaignTable.tsx  # Enhanced with 13 columns
│       │   └── PerformanceChart.tsx
│       ├── package.json
│       ├── .env.local         # Updated config
│       ├── README.md
│       └── DEPLOYMENT.md
├── INTEGRATION_GUIDE.md       # Complete setup guide
└── DEPLOYMENT_CHECKLIST.md    # This file
```

### Key URLs

- **Dashboard**: https://dashboard-7f5ijb2wy-james-projects-5e9a58a0.vercel.app
- **API** (after deployment): `https://ppc-optimizer-api-xxxxx.run.app`
- **Vercel Project**: prj_X4emA7c8J2Rqp3sNNw1HLzaE3q7z

### Commands

```bash
# Deploy API
cd /workspaces/optimizer-dashboard/optimizer
./deploy-api.sh

# Get API URL
gcloud run services describe ppc-optimizer-api --region us-central1 --format='value(status.url)'

# View API logs
gcloud run logs tail --service ppc-optimizer-api --region us-central1

# Redeploy Dashboard
cd /workspaces/optimizer-dashboard/optimizer/dashboard
vercel --prod

# Local API Testing
cd /workspaces/optimizer-dashboard/optimizer
python api.py  # Runs on http://localhost:8080
```

### Dashboard Features

#### Main Metrics
- Total Spend
- Total Sales  
- Average ACOS
- ROAS (Return on Ad Spend)

#### Secondary Metrics
- Total Impressions
- Total Clicks
- Total Conversions
- Average CPC (Cost Per Click)
- Average CTR (Click-Through Rate)
- Conversion Rate

#### Campaign Table (13 Columns)
1. Campaign Name
2. Status (with color coding)
3. Spend ($)
4. Sales ($)
5. ACOS (%)
6. ROAS (calculated)
7. Impressions
8. Clicks
9. CTR (%)
10. CPC ($)
11. Conversions
12. Conv. Rate (%)
13. Last Optimized

#### Additional Sections
- Top Performers (top 3 by ACOS)
- Worst Performers (bottom 3)
- Recent Optimizations
- Performance Chart (7-day trend)

## 🔍 Verification Steps

After deployment:

1. **API Health**: ✅ `curl https://your-api-url.run.app/health`
2. **API Data**: ✅ Returns campaign metrics
3. **Dashboard**: ✅ Shows real data (not mock)
4. **Console**: ✅ No errors in browser console
5. **Refresh**: ✅ Data updates when clicking refresh
6. **Auto-refresh**: ✅ Data updates every 5 minutes

## 📖 Documentation

- **Integration Guide**: `/INTEGRATION_GUIDE.md` - Complete setup walkthrough
- **API Docs**: `/optimizer/API_README.md` - API endpoints and usage
- **Dashboard Docs**: `/optimizer/dashboard/README.md` - Dashboard features
- **Deployment**: `/optimizer/dashboard/DEPLOYMENT.md` - Vercel deployment

## 🚀 Next Steps (Optional)

After basic deployment:

1. **Monitoring**:
   - Set up Cloud Monitoring alerts
   - Configure error reporting
   - Track API usage metrics

2. **Optimization**:
   - Configure automated optimization schedules
   - Set up Cloud Scheduler for periodic runs
   - Customize optimization rules in `ppc_config.yaml`

3. **Security**:
   - Migrate to Secret Manager for all credentials
   - Enable Cloud Run authentication
   - Restrict CORS to specific domains
   - Set up Cloud Armor for DDoS protection

4. **Features**:
   - Add custom date range selection
   - Add campaign filtering and search
   - Add export to CSV functionality
   - Add optimization history tracking
   - Add email notifications for significant changes

5. **CI/CD**:
   - Set up GitHub Actions for automated testing
   - Configure automatic deployment on git push
   - Add integration tests
   - Set up staging environment

## ⚠️ Important Notes

1. **Cost Monitoring**: Set up billing alerts in Google Cloud Console
2. **API Limits**: Amazon Ads API has rate limits (10 requests/second)
3. **Data Refresh**: Dashboard auto-refreshes every 5 minutes
4. **Mock Data Fallback**: Dashboard uses mock data if API is unreachable
5. **Time Zone**: Configure in `ppc_config.yaml` for dayparting features

## 📞 Support Resources

- **Google Cloud Run**: https://cloud.google.com/run/docs
- **Vercel**: https://vercel.com/docs
- **Amazon Ads API**: https://advertising.amazon.com/API/docs
- **FastAPI**: https://fastapi.tiangolo.com
- **Next.js**: https://nextjs.org/docs

---

**Current Status**: Dashboard deployed with enhanced UI, API ready for deployment

**Next Action**: Deploy API to Google Cloud Run using `./deploy-api.sh`
