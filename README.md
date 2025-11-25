# Amazon PPC Optimizer Dashboard

Complete dashboard and API system for Amazon PPC campaign optimization and monitoring.

![Dashboard Status](https://img.shields.io/badge/dashboard-deployed-success)
![API Status](https://img.shields.io/badge/api-ready-blue)
![License](https://img.shields.io/badge/license-MIT-green)

## 🚀 Live Dashboard

**URL**: https://dashboard-7f5ijb2wy-james-projects-5e9a58a0.vercel.app

Currently showing enhanced mock data with:
- 13-column campaign metrics table
- Real-time performance charts
- Top/worst performer analysis
- Recent optimization tracking

## 📊 Features

### Dashboard (Next.js + TypeScript + Tailwind)

**Main Metrics:**
- Total Spend & Sales
- Average ACOS
- ROAS (Return on Ad Spend)

**Secondary Metrics:**
- Total Impressions, Clicks, Conversions
- Average CPC, CTR, Conversion Rate

**Campaign Table (13 Columns):**
1. Campaign Name
2. Status (color-coded)
3. Spend ($)
4. Sales ($)
5. ACOS (%)
6. ROAS
7. Impressions
8. Clicks
9. CTR (%)
10. CPC ($)
11. Conversions
12. Conv. Rate (%)
13. Last Optimized

**Additional Sections:**
- Top 3 Performers by ACOS
- Recent Optimization Actions
- 7-Day Performance Chart
- Auto-refresh every 5 minutes

### API (FastAPI + Python)

**Endpoints:**
- `GET /api/dashboard` - Comprehensive campaign metrics
- `GET /api/campaigns` - List all campaigns
- `POST /api/optimize` - Run optimization
- `GET /api/verify-connection` - Test Amazon Ads API

**Features:**
- Google Secret Manager integration
- Automatic credential loading
- CORS support for dashboard
- Error handling with mock data fallback
- Docker containerization
- Cloud Run ready

## 🏗️ Architecture

```
┌─────────────────┐
│   Dashboard     │  Next.js App (Vercel)
│  (TypeScript)   │  https://dashboard-...vercel.app
└────────┬────────┘
         │ HTTPS
         ▼
┌─────────────────┐
│   API Server    │  FastAPI (Cloud Run)
│   (Python)      │  https://ppc-optimizer-api-...run.app
└────────┬────────┘
         │
         ├─────────► Google Secret Manager
         │          (Encrypted credentials)
         │
         └─────────► Amazon Ads API
                    (Campaign data & optimization)
```

## 📁 Project Structure

```
optimizer-dashboard/
├── README.md                    # This file
├── QUICKSTART.md               # Quick deployment guide
├── INTEGRATION_GUIDE.md        # Detailed setup instructions
├── DEPLOYMENT_CHECKLIST.md     # Deployment verification
│
└── optimizer/
    ├── api.py                  # FastAPI server
    ├── main                    # Core PPC optimizer (Python)
    ├── setup-secrets.sh        # Secret Manager setup
    ├── deploy-api.sh           # Cloud Run deployment
    ├── Dockerfile              # Container config
    ├── cloudbuild.yaml         # Cloud Build config
    ├── requirements.txt        # Python dependencies
    ├── ppc_config.yaml         # Optimizer configuration
    ├── API_README.md           # API documentation
    │
    └── dashboard/
        ├── app/
        │   ├── page.tsx        # Main dashboard page
        │   ├── layout.tsx      # Root layout
        │   └── globals.css     # Global styles
        ├── components/
        │   ├── MetricCard.tsx
        │   ├── CampaignTable.tsx
        │   └── PerformanceChart.tsx
        ├── package.json
        ├── .env.local          # Environment config
        ├── README.md           # Dashboard docs
        └── DEPLOYMENT.md       # Vercel deployment
```

## 🚀 Quick Start

### 1. Setup Google Secret Manager

```bash
cd optimizer

# Set your Google Cloud project
export GOOGLE_CLOUD_PROJECT=your-project-id

# Run setup script (will prompt for credentials)
./setup-secrets.sh
```

### 2. Deploy API to Cloud Run

```bash
# Deploy with automatic secret mounting
./deploy-api.sh
```

You'll get an API URL like: `https://ppc-optimizer-api-xxxxx.run.app`

### 3. Update Dashboard

```bash
cd dashboard

# Add API URL to Vercel
vercel env add NEXT_PUBLIC_API_URL production
# Enter: https://ppc-optimizer-api-xxxxx.run.app/api

# Add Profile ID
vercel env add NEXT_PUBLIC_PROFILE_ID production
# Enter: 1780498399290938

# Redeploy
vercel --prod
```

### 4. Verify

```bash
# Test API
curl https://your-api-url.run.app/health
curl "https://your-api-url.run.app/api/dashboard?profileId=YOUR_PROFILE_ID"

# Check dashboard - should now show real data
```

## 📖 Documentation

| Guide | Description |
|-------|-------------|
| [QUICKSTART.md](QUICKSTART.md) | Fast deployment with Secret Manager |
| [INTEGRATION_GUIDE.md](INTEGRATION_GUIDE.md) | Complete setup walkthrough |
| [DEPLOYMENT_CHECKLIST.md](DEPLOYMENT_CHECKLIST.md) | Verification checklist |
| [optimizer/API_README.md](optimizer/API_README.md) | API documentation |
| [optimizer/dashboard/README.md](optimizer/dashboard/README.md) | Dashboard features |

## 🛠️ Development

### Local API Testing

```bash
cd optimizer

# Install dependencies
pip install -r requirements.txt

# Set credentials
export AMAZON_CLIENT_ID="your-client-id"
export AMAZON_CLIENT_SECRET="your-secret"
export AMAZON_REFRESH_TOKEN="your-token"
export AMAZON_PROFILE_ID="your-profile-id"

# Run API server
python api.py
```

API runs at `http://localhost:8080`

### Local Dashboard Testing

```bash
cd optimizer/dashboard

# Install dependencies
npm install

# Update .env.local
echo "NEXT_PUBLIC_API_URL=http://localhost:8080/api" > .env.local

# Run dev server
npm run dev
```

Dashboard runs at `http://localhost:3000`

## 🔐 Security

### Credentials Storage

**✅ Production (Recommended):**
- Use Google Secret Manager
- Credentials encrypted at rest
- IAM-controlled access
- Automatic versioning
- Audit logging

**⚠️ Development Only:**
- Environment variables for local testing
- Never commit credentials to git
- Use `.env.local` (gitignored)

### Best Practices

1. ✅ Use Secret Manager for all cloud deployments
2. ✅ Rotate credentials regularly
3. ✅ Enable Cloud Run authentication for production
4. ✅ Restrict CORS to specific domains
5. ✅ Monitor API usage and set alerts
6. ✅ Use HTTPS only (enforced)
7. ✅ Implement rate limiting

## 💰 Cost Estimates

### Google Cloud (Monthly)

| Service | Usage | Cost |
|---------|-------|------|
| Cloud Run | Small API, <100k requests | **Free** - $5 |
| Secret Manager | 1 secret, 10k accesses | **Free** - $1 |
| Container Registry | < 1 GB storage | **Free** |
| **Total** | | **~$0-6/month** |

### Vercel (Dashboard Hosting)

| Plan | Cost | Limits |
|------|------|--------|
| Hobby | **$0/month** | Personal projects, 100 GB bandwidth |
| Pro | **$20/month** | Production use, 1 TB bandwidth |

## 🔧 Configuration

### Optimizer Settings

Edit `optimizer/ppc_config.yaml`:

```yaml
# Bid Optimization
optimization:
  bid_adjustment:
    enabled: true
    min_bid: 0.20
    max_bid: 5.00
    adjustment_factor: 0.15

# Dayparting (time-based adjustments)
  dayparting:
    enabled: true
    timezone: America/New_York
    high_performance_hours: [9-20]
    high_performance_multiplier: 1.2

# Campaign Management
  campaign_management:
    enabled: true
    target_acos: 25.0
    pause_threshold: 40.0
```

### Dashboard Customization

Colors, thresholds, and display options in:
- `optimizer/dashboard/tailwind.config.js`
- `optimizer/dashboard/app/page.tsx`
- `optimizer/dashboard/components/*.tsx`

## 📈 Monitoring

### View Logs

```bash
# API logs
gcloud run logs tail --service ppc-optimizer-api --region us-central1

# Dashboard logs
vercel logs --follow
```

### Metrics

```bash
# API metrics
gcloud run services describe ppc-optimizer-api --region us-central1

# Monitor in Google Cloud Console
open https://console.cloud.google.com/run
```

## 🐛 Troubleshooting

### Dashboard Shows Mock Data

**Check:**
1. API is deployed and accessible
2. `NEXT_PUBLIC_API_URL` is set in Vercel
3. URL doesn't contain "your-cloud-function-url"

**Fix:**
```bash
cd optimizer/dashboard
vercel env add NEXT_PUBLIC_API_URL production
vercel --prod
```

### API Returns 500

**Check logs:**
```bash
gcloud run logs read --service ppc-optimizer-api --region us-central1 --limit 50
```

**Common causes:**
- Missing or invalid credentials in Secret Manager
- Profile ID incorrect
- Amazon Ads API rate limits
- Network connectivity issues

**Fix:**
```bash
# Update secrets
./setup-secrets.sh

# Redeploy
./deploy-api.sh
```

### CORS Errors

Update `api.py`:
```python
app.add_middleware(
    CORSMiddleware,
    allow_origins=["https://your-dashboard.vercel.app"],
    ...
)
```

## 🚀 Next Steps

After basic deployment:

1. **Monitoring & Alerts**
   - Set up Cloud Monitoring
   - Configure budget alerts
   - Enable error reporting

2. **Automated Optimization**
   - Configure Cloud Scheduler
   - Set optimization schedules
   - Add webhook notifications

3. **Advanced Features**
   - Custom date range selection
   - Campaign filtering
   - Export to CSV
   - Email reports
   - Slack/Discord notifications

4. **CI/CD**
   - GitHub Actions for testing
   - Automatic deployment on push
   - Staging environment

## 📞 Support

- **Issues**: Create a GitHub issue
- **API Docs**: [optimizer/API_README.md](optimizer/API_README.md)
- **Dashboard**: [optimizer/dashboard/README.md](optimizer/dashboard/README.md)
- **Google Cloud**: https://cloud.google.com/run/docs
- **Amazon Ads API**: https://advertising.amazon.com/API/docs

## 📄 License

MIT License - See LICENSE file

## 🙏 Acknowledgments

Built with:
- [Next.js](https://nextjs.org/) - React framework
- [FastAPI](https://fastapi.tiangolo.com/) - Python API framework
- [Tailwind CSS](https://tailwindcss.com/) - Styling
- [Recharts](https://recharts.org/) - Data visualization
- [Google Cloud Run](https://cloud.google.com/run) - API hosting
- [Vercel](https://vercel.com/) - Dashboard hosting

---

**Status**: Dashboard deployed ✅ | API ready for deployment ⏳

**Current Dashboard**: https://dashboard-7f5ijb2wy-james-projects-5e9a58a0.vercel.app

**Next Action**: Run `./setup-secrets.sh` and `./deploy-api.sh` to connect real data
