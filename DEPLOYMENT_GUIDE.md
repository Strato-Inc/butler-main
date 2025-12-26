# Deployment Guide: Ascilla

This guide will help you deploy:
- **Client (React/Vite)** → Vercel ✅ (Already done)
- **Server (Express.js)** → Railway (Recommended) or Render

---

## 🚂 Option 1: Railway (Recommended)

### Why Railway?
- ✅ Better free tier (500 hours/month)
- ✅ Simpler setup
- ✅ Automatic HTTPS
- ✅ Better for Node.js apps
- ✅ Easy environment variable management

### Step-by-Step Railway Deployment:

#### 1. **Prepare Your Server**
The server is already configured with:
- `railway.json` - Railway configuration
- `Procfile` - Process file for Railway
- Environment variable support

#### 2. **Deploy to Railway**

1. **Sign up/Login to Railway**
   - Go to [railway.app](https://railway.app)
   - Sign up with GitHub (recommended)

2. **Create New Project**
   - Click "New Project"
   - Select "Deploy from GitHub repo"
   - Connect your GitHub account
   - Select your `ascilla` repository
   - Choose "Deploy Now"

3. **Configure the Service**
   - Railway will auto-detect it's a Node.js app
   - Set the **Root Directory** to `server`
     - Go to Settings → Source → Root Directory → Set to `server`

4. **Set Environment Variables**
   - Go to **Variables** tab
   - Add these environment variables:
     ```
     PORT=5000
     GEMINI_API_KEY=your_actual_gemini_api_key_here
     FRONTEND_URL=https://your-vercel-app.vercel.app
     ```
   - Replace `your-vercel-app.vercel.app` with your actual Vercel domain

5. **Deploy**
   - Railway will automatically deploy
   - Wait for deployment to complete
   - Copy the generated URL (e.g., `https://ascilla-production.up.railway.app`)

#### 3. **Update Vercel Client**

1. **Go to Vercel Dashboard**
   - Open your project settings
   - Go to **Environment Variables**

2. **Add Environment Variable**
   ```
   VITE_API_URL=https://your-railway-app.up.railway.app
   ```
   - Replace with your actual Railway URL
   - **Important**: Don't include `/api/chat` - just the base URL (e.g., `https://ascilla-production.up.railway.app`)

3. **Redeploy**
   - Go to **Deployments** tab
   - Click the three dots on the latest deployment
   - Click **Redeploy**

---

## 🌐 Option 2: Render (Alternative)

### Step-by-Step Render Deployment:

#### 1. **Sign up/Login to Render**
   - Go to [render.com](https://render.com)
   - Sign up with GitHub

#### 2. **Create New Web Service**
   - Click "New +" → "Web Service"
   - Connect your GitHub repository
   - Select your `ascilla` repository

#### 3. **Configure Service**
   - **Name**: `ascilla-server` (or any name)
   - **Environment**: `Node`
   - **Build Command**: `cd server && npm install`
   - **Start Command**: `cd server && npm start`
   - **Root Directory**: Leave empty (Render will use root)

#### 4. **Set Environment Variables**
   - Scroll down to **Environment Variables**
   - Add:
     ```
     PORT=5000
     GEMINI_API_KEY=your_actual_gemini_api_key_here
     FRONTEND_URL=https://your-vercel-app.vercel.app
     ```

#### 5. **Deploy**
   - Click "Create Web Service"
   - Wait for deployment
   - Copy the URL (e.g., `https://ascilla-server.onrender.com`)

#### 6. **Update Vercel Client**
   - Same as Railway steps above
   - Use your Render URL instead

---

## 🔧 Post-Deployment Checklist

### ✅ Server (Railway/Render)
- [ ] Environment variables set correctly
- [ ] Server is running (check logs)
- [ ] API endpoint accessible (test: `https://your-server-url/api/chat`)
- [ ] CORS configured for your Vercel domain

### ✅ Client (Vercel)
- [ ] `VITE_API_URL` environment variable set
- [ ] Client redeployed after adding env var
- [ ] Test API connection from deployed client

### ✅ Testing
1. Open your Vercel app
2. Try sending a message
3. Check browser console for errors
4. Check server logs for requests

---

## 🐛 Troubleshooting

### Issue: CORS Errors
**Solution**: Make sure `FRONTEND_URL` in server matches your exact Vercel domain (including `https://`)

### Issue: API Not Found (404)
**Solution**: 
- Check that `VITE_API_URL` in Vercel includes the full URL
- Make sure the URL doesn't have `/api/chat` at the end (the code adds it)

### Issue: Server Crashes
**Solution**: 
- Check Railway/Render logs
- Verify `GEMINI_API_KEY` is set correctly
- Check that `PORT` is set (Railway/Render auto-sets this, but verify)

### Issue: Environment Variables Not Working
**Solution**:
- In Vercel: Make sure to redeploy after adding env vars
- In Railway/Render: Restart the service after adding env vars

---

## 📝 Environment Variables Summary

### Server (Railway/Render):
```
PORT=5000
GEMINI_API_KEY=your_gemini_api_key
FRONTEND_URL=https://your-vercel-app.vercel.app
```

### Client (Vercel):
```
VITE_API_URL=https://your-railway-app.up.railway.app
```

**Important Notes**:
- Don't include `/api/chat` in `VITE_API_URL` - just the base URL
- The code automatically appends `/api/chat` to the base URL
- Example: If Railway gives you `https://ascilla-production.up.railway.app`, use exactly that (no trailing slash)

---

## 🎉 You're Done!

Once deployed:
- Your client will be at: `https://your-app.vercel.app`
- Your server will be at: `https://your-server.up.railway.app` (or `.onrender.com`)

The client will automatically use the production API URL when `VITE_API_URL` is set!

