# Deployment Guide for SYVRAH AI

This guide covers how to deploy the SYVRAH AI website to production.

## 1. Recommended: Deploy to Vercel (Easiest)

Vercel is the creators of Next.js and provides the best experience.

### Steps:
1. **Push code to GitHub/GitLab/Bitbucket**.
2. **Go to Vercel.com** and sign up/login.
3. Click **"Add New..."** -> **"Project"**.
4. Import your repository.
5. **Configure Environment Variables**:
   In the configuration step, expand "Environment Variables" and add the following (copy values from your `.env.local`):
   
   - `NEXT_PUBLIC_FIREBASE_API_KEY`
   - `NEXT_PUBLIC_FIREBASE_AUTH_DOMAIN`
   - `NEXT_PUBLIC_FIREBASE_PROJECT_ID`
   - `NEXT_PUBLIC_FIREBASE_STORAGE_BUCKET`
   - `NEXT_PUBLIC_FIREBASE_MESSAGING_SENDER_ID`
   - `NEXT_PUBLIC_FIREBASE_APP_ID`
   - `NEXT_PUBLIC_ADMIN_EMAIL` (Set this to `syvrah.ai@gmail.com`)
   - `OPENROUTER_API_KEY` (Required for AI Chat)

6. Click **Deploy**.

## 2. Deploy to Netlify

1. **Push code to Git provider**.
2. **Go to Netlify.com** -> **"Add new site"** -> **"Import an existing project"**.
3. Connect Git provider and select repo.
4. **Build settings**:
   - Build command: `npm run build`
   - Publish directory: `.next` (Netlify usually detects this automatically via Next.js plugin)
5. **Environment Variables**:
   - Go to "Site configuration" -> "Environment variables" and add all variables listed above.

## 3. Important: Post-Deployment Setup

### Firestore Rules
Ensure your Firestore rules in the Firebase Console match the `firestore.rules` file in this repository to secure your data.

### Authentication Domains
1. Go to **Firebase Console** -> **Authentication** -> **Settings** -> **Authorized Domains**.
2. Add your new production domain (e.g., `syvrah.ai`, `your-project.vercel.app`).
   *Without this, Google Sign-In and other auth methods will fail.*

### CORS (If applicable)
If you have any cloud functions or external API calls, ensure they allow requests from your production domain.
