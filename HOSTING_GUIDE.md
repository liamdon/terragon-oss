# Terragon Self-Hosting Guide

A step-by-step guide for hosting Terragon as an internal tool for ~100 developers.

---

## Table of Contents

1. [Overview & Cost Estimate](#overview--cost-estimate)
2. [Step 1: PostgreSQL (Neon)](#step-1-postgresql-neon)
3. [Step 2: Redis (Upstash)](#step-2-redis-upstash)
4. [Step 3: Sandbox Provider (E2B)](#step-3-sandbox-provider-e2b)
5. [Step 4: File Storage (Cloudflare R2)](#step-4-file-storage-cloudflare-r2)
6. [Step 5: GitHub OAuth App](#step-5-github-oauth-app)
7. [Step 6: GitHub App (for PR automation)](#step-6-github-app-for-pr-automation)
8. [Step 7: Frontend Hosting (Vercel)](#step-7-frontend-hosting-vercel)
9. [Step 8: WebSocket Service (PartyKit)](#step-8-websocket-service-partykit)
10. [Step 9: Email Service (Resend) - Optional](#step-9-email-service-resend---optional)
11. [Step 10: LLM Provider Keys](#step-10-llm-provider-keys)
12. [Step 11: Generate Secrets](#step-11-generate-secrets)
13. [Step 12: Configure Environment Variables](#step-12-configure-environment-variables)
14. [Step 13: Deploy](#step-13-deploy)
15. [Step 14: Disable Billing Features](#step-14-disable-billing-features)

---

## Overview & Cost Estimate

For an internal tool with ~100 developers, estimated monthly costs:

| Service                  | Plan              | Est. Monthly Cost                      |
| ------------------------ | ----------------- | -------------------------------------- |
| Neon PostgreSQL          | Scale             | ~$69                                   |
| Upstash Redis            | Pay-as-you-go     | ~$10-30                                |
| E2B Sandboxes            | Pro               | $150 + usage (~$0.05/hr per sandbox)   |
| Cloudflare R2            | Pay-as-you-go     | ~$5-15                                 |
| Vercel                   | Pro Team          | $20/seat (or flat team pricing)        |
| PartyKit                 | Free (Cloudflare) | $0 (uses Cloudflare Workers)           |
| Resend (optional)        | Free or Pro       | $0-20                                  |
| **Infrastructure Total** |                   | **~$250-350/month + AI/sandbox usage** |

The majority of your costs will be **LLM API usage** and **E2B sandbox time**, which are usage-based.

---

## Step 1: PostgreSQL (Neon)

Neon is a serverless PostgreSQL with zero maintenance, automatic backups, and scale-to-zero.

### Sign Up

1. Go to [neon.tech](https://neon.tech)
2. Click **Sign Up** (GitHub, Google, or email)
3. Create a new **Project** (this is your top-level container)

### Recommended Plan

**Scale Plan - $69/month**

- 50 GB storage (plenty for 100 devs)
- 750 compute hours/month
- 14-day point-in-time restore
- 1,000 projects

For lighter usage, the **Launch Plan ($19/month)** may suffice initially.

### Setup Steps

1. After creating a project, Neon auto-creates a `main` branch with a default database
2. Go to **Dashboard → Connection Details**
3. Copy the connection string (looks like `postgresql://user:pass@ep-xyz.region.neon.tech/neondb?sslmode=require`)
4. Save this as your `DATABASE_URL`

### Important Notes

- Neon requires SSL (`?sslmode=require` in connection string)
- The free tier (0.5 GB) is fine for initial testing

---

## Step 2: Redis (Upstash)

Upstash is serverless Redis with HTTP API - zero maintenance, pay-per-request.

### Sign Up

1. Go to [upstash.com](https://upstash.com)
2. Click **Sign Up** (GitHub, Google, or email)
3. Navigate to **Redis** in the dashboard

### Recommended Plan

**Pay-as-you-go** (no fixed plan needed)

- First 500K commands/month free
- $0.2 per 100K commands after that
- First 1 GB storage free, then $0.25/GB

For predictable costs, consider **Fixed 1GB Plan ($10/month)**.

### Setup Steps

1. Click **Create Database**
2. Choose a region close to your Vercel deployment (e.g., `us-east-1`)
3. Name it (e.g., `terragon-prod`)
4. After creation, go to the database details page
5. Copy:
   - **UPSTASH_REDIS_REST_URL** → use as `REDIS_URL`
   - **UPSTASH_REDIS_REST_TOKEN** → use as `REDIS_TOKEN`

### Important Notes

- Use the **REST API** endpoint (not the Redis protocol URL) - the codebase uses `@upstash/redis` which requires HTTP
- Enable **Eviction** if you want automatic memory management

---

## Step 3: Sandbox Provider (E2B)

E2B provides secure cloud sandboxes for code execution.

### Sign Up

1. Go to [e2b.dev](https://e2b.dev)
2. Click **Sign Up** (GitHub or email)
3. Navigate to **Dashboard → API Keys**

### Recommended Plan

**Pro Plan - $150/month**

- 24-hour sandbox sessions (vs 1-hour on Hobby)
- 100 concurrent sandboxes (sufficient for 100 devs)
- Lower per-second rates at higher usage tiers

The **Hobby Plan (free, $100 credit)** works for initial testing.

### Setup Steps

1. Go to **Settings → API Keys**
2. Click **Create API Key**
3. Copy the key → save as `E2B_API_KEY`

### Important Notes

- Usage is billed per-second (~$0.05/hour for 1 vCPU)
- Monitor usage in the E2B dashboard to avoid surprises
- Consider setting up usage alerts

---

## Step 4: File Storage (Cloudflare R2)

R2 is S3-compatible object storage with **zero egress fees**.

### Sign Up

1. Go to [cloudflare.com](https://cloudflare.com)
2. Create account or sign in
3. Navigate to **R2 Object Storage** in sidebar
4. You may need to add a payment method to enable R2

### Pricing

- **Storage**: $0.015/GB/month
- **Class A Operations** (writes): $4.50/million
- **Class B Operations** (reads): $0.36/million
- **Egress**: **FREE** (this is the killer feature)
- **Free tier**: 10 GB storage, 1M Class A, 10M Class B/month

### Setup Steps

#### Create Buckets

You need **two buckets**: one public, one private.

1. Go to **R2 → Overview → Create bucket**
2. Create first bucket: `terragon-public`
   - Location: Auto (or choose region)
3. Create second bucket: `terragon-private`

#### Make Public Bucket Accessible

1. Select `terragon-public` bucket
2. Go to **Settings → Public access**
3. Either:
   - Enable **r2.dev subdomain** (for testing only), or
   - Add a **Custom domain** (recommended for production)
4. Note the public URL (e.g., `https://pub-xxx.r2.dev` or your custom domain)

#### Generate API Credentials

1. Go to **R2 → Overview → Manage R2 API Tokens**
2. Click **Create API token**
3. Configure:
   - Name: `terragon-prod`
   - Permissions: **Object Read & Write**
   - Specify buckets: Select both buckets
4. Click **Create API Token**
5. Copy and save:
   - **Access Key ID** → `R2_ACCESS_KEY_ID`
   - **Secret Access Key** → `R2_SECRET_ACCESS_KEY`

#### Get Account ID

1. Go to any R2 bucket
2. Look at URL: `https://dash.cloudflare.com/<ACCOUNT_ID>/r2/...`
3. Or find in **Workers & Pages → Overview** in the right sidebar
4. Save as `R2_ACCOUNT_ID`

### Environment Variables Summary

```
R2_ACCESS_KEY_ID=<from API token>
R2_SECRET_ACCESS_KEY=<from API token>
R2_ACCOUNT_ID=<your account ID>
R2_BUCKET_NAME=terragon-public
R2_PRIVATE_BUCKET_NAME=terragon-private
R2_PUBLIC_URL=https://your-public-bucket-domain.com
```

---

## Step 5: GitHub OAuth App

This enables "Sign in with GitHub" for your users.

### Setup Steps

1. Go to [github.com/settings/developers](https://github.com/settings/developers)
   - Or: GitHub → Settings → Developer Settings → OAuth Apps
2. Click **New OAuth App**
3. Fill in:
   - **Application name**: `Terragon` (or your internal name)
   - **Homepage URL**: `https://your-terragon-domain.com`
   - **Authorization callback URL**: `https://your-terragon-domain.com/api/auth/callback/github`
4. Click **Register application**
5. On the next page:
   - Copy **Client ID** → `GITHUB_CLIENT_ID`
   - Click **Generate a new client secret**
   - Copy the secret → `GITHUB_CLIENT_SECRET`

### Important Notes

- The callback URL must match exactly
- For local development, create a separate OAuth App with `http://localhost:3000/api/auth/callback/github`

---

## Step 6: GitHub App (for PR automation)

A GitHub App enables automated commits, PRs, and webhook handling.

### Setup Steps

1. Go to [github.com/settings/apps](https://github.com/settings/apps)
   - Or: GitHub → Settings → Developer Settings → GitHub Apps
2. Click **New GitHub App**
3. Fill in basic info:
   - **GitHub App name**: `Terragon Bot` (must be unique on GitHub)
   - **Homepage URL**: `https://your-terragon-domain.com`
4. **Webhook configuration**:
   - **Webhook URL**: `https://your-terragon-domain.com/api/github/webhook`
   - **Webhook secret**: Generate one (see Step 11), save as `GITHUB_WEBHOOK_SECRET`
5. **Repository permissions** (set these):
   - Contents: **Read and write**
   - Issues: **Read and write**
   - Metadata: **Read-only**
   - Pull requests: **Read and write**
   - Commit statuses: **Read-only**
   - Checks: **Read-only**
6. **Subscribe to events**:
   - Pull request
   - Push
   - Check run
   - Check suite
7. **Where can this app be installed?**: Choose based on your org needs
8. Click **Create GitHub App**

### After Creation

1. Note the **App ID** (shown at top) → `GITHUB_APP_ID`
2. Scroll to **Private keys** section
3. Click **Generate a private key**
4. A `.pem` file downloads - this is your `GITHUB_APP_PRIVATE_KEY`
   - Store the contents with newlines escaped: `\n`
   - Example: `-----BEGIN RSA PRIVATE KEY-----\nMIIE...\n-----END RSA PRIVATE KEY-----`
5. Note your app's **public URL slug** → `NEXT_PUBLIC_GITHUB_APP_NAME`

### Install the App

1. Go to your GitHub App's page
2. Click **Install App** in the sidebar
3. Choose your organization/account
4. Select repositories (all or specific ones)

---

## Step 7: Frontend Hosting (Vercel)

Vercel hosts the Next.js frontend with automatic deployments.

### Sign Up

1. Go to [vercel.com](https://vercel.com)
2. Sign up with GitHub (recommended for easy repo access)

### Recommended Plan

**Pro Plan - $20/month per team member**

- Or negotiate a **Team plan** for flat pricing
- Includes 1 TB bandwidth, longer build times, team features

For initial testing, the **Hobby (free)** plan works but is limited to personal/non-commercial use.

### Setup Steps

1. Click **Add New → Project**
2. Import your Terragon repository
3. Configure:
   - **Framework Preset**: Next.js
   - **Root Directory**: `apps/www`
   - **Build Command**: `pnpm build`
   - **Install Command**: `pnpm install`
4. Add environment variables (see Step 12)
5. Click **Deploy**

### Configure Domain

1. Go to **Project → Settings → Domains**
2. Add your custom domain
3. Follow DNS configuration instructions

### Important Notes

- Set up **Preview Deployments** for PR testing
- Configure **Environment Variables** for Production, Preview, and Development separately
- Enable **Speed Insights** and **Web Analytics** (free with Pro)

---

## Step 8: WebSocket Service (PartyKit)

PartyKit provides real-time WebSocket infrastructure. It's now part of Cloudflare and **free to use** when deploying to your own Cloudflare account.

### Setup Steps

#### Option A: Deploy to Cloudflare (Recommended - Free)

1. Ensure you have a Cloudflare account (from Step 4)
2. Install Wrangler CLI: `npm install -g wrangler`
3. Login: `wrangler login`
4. Navigate to `apps/broadcast`
5. Deploy: `npx partykit deploy --with-cloudflare`

#### Option B: Use Managed PartyKit

1. Go to [partykit.io](https://partykit.io)
2. Sign up (uses Cloudflare auth)
3. Deploy from `apps/broadcast`: `npx partykit deploy`

### Environment Variables

After deployment, note your PartyKit URL:

```
NEXT_PUBLIC_BROADCAST_HOST=your-party.your-account.partykit.dev
NEXT_PUBLIC_BROADCAST_URL=wss://your-party.your-account.partykit.dev
```

### Important Notes

- PartyKit uses Cloudflare Workers and Durable Objects under the hood
- Pricing is based on Cloudflare Workers usage (generous free tier)

---

## Step 9: Email Service (Resend) - Optional

Resend handles transactional emails (onboarding, notifications). Skip if you don't need email features.

### Sign Up

1. Go to [resend.com](https://resend.com)
2. Click **Sign Up**

### Recommended Plan

**Free Plan** (sufficient for internal tool)

- 3,000 emails/month
- 100 emails/day

Or **Pro Plan ($20/month)** for 50,000 emails/month.

### Setup Steps

1. Go to **API Keys**
2. Click **Create API Key**
3. Name it (e.g., `terragon-prod`)
4. Copy the key → `RESEND_API_KEY`

### Configure Domain (Optional but Recommended)

1. Go to **Domains → Add Domain**
2. Add your sending domain
3. Add the DNS records Resend provides (DKIM, SPF)
4. Verify the domain

---

## Step 10: LLM Provider Keys

You mentioned you already have keys. Ensure you have:

```
ANTHROPIC_API_KEY=sk-ant-...     # Required - primary AI engine
OPENAI_API_KEY=sk-...            # Optional - for commit message generation
```

Optional additional providers (if using):

```
GOOGLE_AI_STUDIO_API_KEY=...     # For Gemini models
OPENROUTER_API_KEY=...           # For multi-model access
```

---

## Step 11: Generate Secrets

Generate these random secrets for security:

```bash
# Better Auth secret (session encryption)
openssl rand -hex 32
# Save as BETTER_AUTH_SECRET

# GitHub webhook secret
openssl rand -hex 32
# Save as GITHUB_WEBHOOK_SECRET

# Internal shared secret (service-to-service auth)
openssl rand -hex 32
# Save as INTERNAL_SHARED_SECRET

# Encryption master key (minimum 32 characters)
openssl rand -hex 32
# Save as ENCRYPTION_MASTER_KEY
```

---

## Step 12: Configure Environment Variables

### Complete Production Environment Variables

Create these in Vercel (Project → Settings → Environment Variables):

```bash
# === DATABASE ===
DATABASE_URL=postgresql://user:pass@ep-xxx.region.neon.tech/neondb?sslmode=require

# === REDIS ===
REDIS_URL=https://xxx.upstash.io
REDIS_TOKEN=AXxxxx

# === AI PROVIDERS ===
ANTHROPIC_API_KEY=sk-ant-xxx
OPENAI_API_KEY=sk-xxx                    # Optional

# === SANDBOX ===
E2B_API_KEY=e2b_xxx

# === FILE STORAGE ===
R2_ACCESS_KEY_ID=xxx
R2_SECRET_ACCESS_KEY=xxx
R2_ACCOUNT_ID=xxx
R2_BUCKET_NAME=terragon-public
R2_PRIVATE_BUCKET_NAME=terragon-private
R2_PUBLIC_URL=https://your-r2-domain.com

# === GITHUB OAUTH ===
GITHUB_CLIENT_ID=xxx
GITHUB_CLIENT_SECRET=xxx

# === GITHUB APP ===
GITHUB_APP_ID=123456
GITHUB_APP_PRIVATE_KEY="-----BEGIN RSA PRIVATE KEY-----\n...\n-----END RSA PRIVATE KEY-----"
GITHUB_WEBHOOK_SECRET=xxx
NEXT_PUBLIC_GITHUB_APP_NAME=terragon-bot

# === AUTH ===
BETTER_AUTH_SECRET=xxx
BETTER_AUTH_URL=https://your-terragon-domain.com

# === SECURITY ===
ENCRYPTION_MASTER_KEY=xxx
INTERNAL_SHARED_SECRET=xxx

# === REALTIME ===
NEXT_PUBLIC_BROADCAST_HOST=your-party.partykit.dev
NEXT_PUBLIC_BROADCAST_URL=wss://your-party.partykit.dev

# === EMAIL (Optional) ===
RESEND_API_KEY=re_xxx

# === URLS ===
NEXT_PUBLIC_DOCS_URL=https://docs.your-domain.com  # If hosting docs separately
```

### PartyKit Environment Variables

In `apps/broadcast`, create `.env` or configure in PartyKit dashboard:

```bash
BETTER_AUTH_URL=https://your-terragon-domain.com
INTERNAL_SHARED_SECRET=xxx
E2B_API_KEY=e2b_xxx
```

---

## Step 13: Deploy

### Initial Database Setup

```bash
# Push database schema to Neon
pnpm -C packages/shared drizzle-kit push
```

### Deploy Frontend (Vercel)

1. Push to your main branch
2. Vercel auto-deploys from GitHub
3. Or manually: `vercel --prod` from `apps/www`

### Deploy WebSocket Service (PartyKit)

```bash
cd apps/broadcast
npx partykit deploy
```

### Deploy Documentation (Optional)

```bash
cd apps/docs
vercel --prod
```

---

## Step 14: Disable Billing Features

Since you're not charging users, disable Stripe and treat all users as premium.

### Option 1: Feature Flags (Recommended)

1. Access the admin panel at `https://your-domain.com/admin`
2. Navigate to Feature Flags
3. Disable any billing-related flags

### Option 2: Code Modification

In `packages/shared/src/model/feature-flags-definitions.ts`, you can set billing features to disabled by default.

### Option 3: Database

Set all users to have premium status directly in the database:

```sql
-- Example: Give all users premium subscription status
UPDATE users SET subscription_tier = 'pro' WHERE subscription_tier IS NULL;
```

---

## Post-Deployment Checklist

- [ ] Verify GitHub OAuth login works
- [ ] Install GitHub App on your organization's repositories
- [ ] Test creating a new thread/task
- [ ] Verify sandbox creation works (check E2B dashboard)
- [ ] Test file uploads (check R2 buckets)
- [ ] Verify real-time updates work (PartyKit)
- [ ] Send test email (if Resend configured)
- [ ] Set up monitoring/alerts in each service dashboard

---

## Troubleshooting

### Database Connection Issues

- Ensure `?sslmode=require` is in your DATABASE_URL
- Check Neon dashboard for connection limits
- Verify IP allowlist if configured

### Sandbox Failures

- Check E2B API key is valid
- Monitor E2B dashboard for errors
- Verify concurrent sandbox limits

### WebSocket Issues

- Ensure PartyKit is deployed and running
- Check CORS settings if on different domains
- Verify `INTERNAL_SHARED_SECRET` matches between services

### GitHub Webhook Issues

- Verify webhook URL is correct
- Check webhook secret matches
- View webhook delivery logs in GitHub App settings

---

## Resources

- [Neon Documentation](https://neon.tech/docs)
- [Upstash Documentation](https://upstash.com/docs)
- [E2B Documentation](https://e2b.dev/docs)
- [Cloudflare R2 Documentation](https://developers.cloudflare.com/r2/)
- [Vercel Documentation](https://vercel.com/docs)
- [PartyKit Documentation](https://docs.partykit.io/)
- [GitHub Apps Documentation](https://docs.github.com/en/apps)
- [Resend Documentation](https://resend.com/docs)
