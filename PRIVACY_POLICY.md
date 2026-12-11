# Privacy Policy — GymDashboard

**Effective Date:** December 8, 2026  
**Package:** `com.coachpro.gymdashboard`

## 1. Overview
GymDashboard is a Personal Trainer (PT) and Client nutrition coaching application. We respect your privacy and collect only the data required to deliver PT-Client meal planning, daily macro logging, and progress tracking.

## 2. Information We Store
When you create an account and use GymDashboard, the following information is stored securely in our **Supabase** backend (encrypted in transit via TLS and at rest):
- **Account Information:** Email address, full name, account role (`coach` or `client`), language preference, and Coach pairing invite code.
- **Coaching & Nutrition Data:** Assigned meal plans, meal plan items, daily food logs, custom food entries, and PT notes.
- **Fitness Check-In Data:** Weight check-ins (kg) and optional daily notes submitted by the Client for PT review.
- **Subscription Status (Coaches Only):** Entitlement status (`is_pro`) managed via Google Play Billing and RevenueCat. Client accounts are always free and have no subscription billing data.

## 3. How We Use Your Data
Your data is used strictly for:
- Authenticating your account and securing Coach-Client access controls.
- Synchronizing meal plans, daily food completion, and weight check-ins between a Client and their paired Personal Trainer.
- Verifying active Coach Pro subscription entitlements.

## 4. Data Sharing & Third Parties
- **We NEVER sell, rent, or trade your personal data, emails, meal plans, or fitness logs to third parties or advertisers.**
- Infrastructure subprocessors used strictly to operate the service: **Supabase** (authentication & PostgreSQL storage) and **RevenueCat / Google Play** (Coach subscription verification only).

## 5. Data Retention & Account Deletion
You retain full ownership of your data. You may request account export or permanent deletion of your profile, meal plans, daily logs, and weight check-ins at any time by contacting our support email. Upon verified request, all associated records are permanently deleted from Supabase.
