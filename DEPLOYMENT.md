# Vaibhav Portfolio — Firebase Spark Plan Guide

## Existing Firebase Services Reused (Free Spark Plan)
This application reuses the existing Firebase project configured in `firebase-applet-config.json` without creating duplicate databases or requiring paid services:
- **Firebase Project ID**: `river-connection-fskhn`
- **Cloud Firestore Database ID**: `ai-studio-vaibhavpixelartp-3ddb1f9a-abfe-4885-b1d4-92ba9ed0acb0`
- **Authentication**: Firebase Auth (Google Sign-In popup via `signInWithPopup`)
- **Project Images**: Local files placed in `public/images/` (referenced as `/images/your-file.png`) or externally hosted `https://` image URLs stored directly in Firestore. Firebase Storage is **not** used.

## Firestore Collections
- `siteConfig/public`: Public site copy, contact email, tech stack, and booking availability rules.
- `projects`: Portfolio projects (`published == true` publicly readable; admin CRUD).
- `apps`: Portfolio apps (`published == true` publicly readable; admin CRUD).
- `bookings`: Private call booking requests (public create only with paired `bookingSlots` lock; admin read/update/delete).
- `bookingSlots`: Public PII-free lock docs (`YYYY-MM-DD_HH-mm`) preventing double-booking atomically.
- `contactMessages`: Private contact inquiries (public create only; admin read/update/delete).
- `adminUsers`: Authorized administrator directory keyed by Firebase Auth UID.
- `media`: Saved local image paths and external image URLs referenced in Firestore.

## Security Rules
- **`firestore.rules`**: Default-deny, strict schema/type/size validation, PII isolation on `bookings` and `contactMessages`, atomic booking slot locking, and admin gating via verified email (`ashamore707@gmail.com`) or matching `adminUsers/{uid}` record.

## Manual Steps
1. **Authorized Domains** *(only if using a custom domain or `http://localhost:3000`)*: Open Firebase Console → **Authentication → Settings → Authorized domains** and add your domain. Your AI Studio dev and shared preview URLs are already authorized.
2. **Initial Content**: Sign in at `/admin/login` with **`ashamore707@gmail.com`**, open **Admins** and click **Sync my account** to record your UID in `adminUsers`, then open **Content & availability** to save your real profile, email, and booking hours.
3. **Project Images**: Drop local screenshots into `public/images/` and enter `/images/filename.png` in the project editor, or paste any externally hosted `https://` image URL.

## Optional Environment Variables (None Required)
- `PUBLIC_SITE_URL`: Full `https://` origin with no trailing slash for canonical links, Open Graph, `sitemap.xml`, and `robots.txt`.
- `ADMIN_EMAIL`: Optional override for the primary admin email (defaults to `ashamore707@gmail.com`).
- `RESEND_API_KEY`, `RESEND_FROM_EMAIL`, `ADMIN_NOTIFICATION_EMAIL`: Optional email alert settings for new contacts and bookings. Without `RESEND_API_KEY`, submissions still save to Firestore cleanly.
