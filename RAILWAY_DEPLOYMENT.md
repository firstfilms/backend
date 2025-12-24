# Railway Deployment Guide

## Prerequisites

- Railway account (sign up at [railway.app](https://railway.app))
- GitHub repository with your code
- MongoDB Atlas database (already configured)

## Deployment Steps

### 1. Install Railway CLI (Optional but Recommended)

```bash
npm install -g @railway/cli
```

### 2. Login to Railway

```bash
railway login
```

### 3. Initialize Railway Project

```bash
railway init
```

### 4. Link to Existing Project (if you created one on Railway dashboard)

```bash
railway link
```

### 5. Set Environment Variables

You need to set these environment variables in Railway:

**Required:**

- `MONGODB_URI` - Your MongoDB connection string
- `PORT` - Railway will set this automatically

**Optional:**

- `NODE_ENV` - Set to "production"

### 6. Deploy

```bash
railway up
```

### 7. Get Your Domain

```bash
railway domain
```

## Environment Variables Setup in Railway Dashboard

1. Go to your Railway project dashboard
2. Click on your service
3. Go to "Variables" tab
4. Add:
   - `MONGODB_URI`: `mongodb+srv://firstfilms25:xBqt0m8Pip4KxMv1@cluster0.zoetnxs.mongodb.net/?retryWrites=true&w=majority&appName=Cluster0`
   - `NODE_ENV`: `production`

## Important Notes

- Railway automatically sets the `PORT` environment variable
- Your MongoDB connection is already configured in `config.env`
- The `uploads/` folder is excluded from deployment (use cloud storage for production)
- CORS is configured to allow your Vercel frontend domains

## Troubleshooting

- Check Railway logs: `railway logs`
- Verify environment variables are set correctly
- Ensure MongoDB Atlas allows connections from Railway's IP ranges
- Check if your service is running: `railway status`

## After Deployment

1. Update your frontend CORS settings with the new Railway domain
2. Test your API endpoints
3. Monitor logs for any errors
4. Set up custom domain if needed
