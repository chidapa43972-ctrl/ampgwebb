# ALMONDPROGRESS Official Fanbase

Bilingual fanbase website for Almond & Progress, built with React, TypeScript, Vite, and Firebase.

## Deploy to Vercel

See [DEPLOY_TO_VERCEL_TH.md](./DEPLOY_TO_VERCEL_TH.md) for the Thai step-by-step guide.

## Local development

Requirements: Node.js 20.19+ or 22.12+ recommended for the Vite version in this project.

```bash
npm install
npm run dev
```

Production build:

```bash
npm run build
npm run preview
```

## Backend services

- Firebase Authentication (Google Sign-In)
- Firebase Cloud Firestore (CMS data and Admin Dashboard)

The Firebase web configuration is in `firebase-applet-config.json`. Firebase web API keys are public identifiers; Firestore Security Rules and Authentication authorization are the security boundary. Never commit Firebase Admin SDK service-account credentials or other server secrets.

## Project notes

- `vercel.json` configures Vite output and SPA route rewrites.
- `firestore.rules` contains the Firestore access rules used by this project.
- `supabase/schema.sql` is an optional schema draft; the current Admin Dashboard saves to Firebase Firestore, so Supabase is not required for the existing flow.
- `server.ts` is retained as a legacy local Express preview server. Vercel deployment uses the static Vite build and Firebase services, not the Express file-backed API.
