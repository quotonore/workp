# Netlify Deployment Setup

## Issues Fixed

1. **Session Storage**: Added MongoDB session store (connect-mongo) since serverless functions can't maintain state in memory
2. **Static Files**: Added error handling for static file serving
3. **Error Handling**: Added comprehensive error handling middleware
4. **Session Configuration**: Updated for serverless environment with SameSite cookie policy

## Required Environment Variables

Set these in Netlify dashboard (Site settings → Build & deploy → Environment):

```
MONGODB_URI=your_mongodb_connection_string
SESSION_SECRET=your_session_secret
FIREBASE_API_KEY=your_firebase_key
FIREBASE_AUTH_DOMAIN=your_auth_domain
FIREBASE_PROJECT_ID=your_project_id
FIREBASE_STORAGE_BUCKET=your_storage_bucket
FIREBASE_MESSAGING_SENDER_ID=your_sender_id
FIREBASE_APP_ID=your_app_id
```

## Important Notes

1. **MongoDB Required**: Your app now requires MongoDB for session storage. Set up a free cluster at [MongoDB Atlas](https://www.mongodb.com/cloud/atlas)
2. **Environment Variables**: All sensitive data must be added through Netlify UI, not in .env file
3. **Build Command**: `npm install` - installs all dependencies
4. **Functions Directory**: `/netlify/functions/` - serverless function handler

## Deployment Steps

1. Ensure all environment variables are set in Netlify dashboard
2. Push to your repository
3. Netlify will automatically build and deploy
4. Check deploy logs if issues occur: Deploys → [Latest] → Deployment log

## Troubleshooting

- **500 Error**: Check Netlify function logs (Functions tab)
- **MongoDB Connection**: Verify MONGODB_URI is correct and network access is allowed
- **Static Files**: Ensure public/ folder exists with css/ and js/ subdirectories
- **Views**: Ensure views/ folder contains .ejs templates
