# SOC Shield

SOC Shield is a browser threat-protection platform with a Next.js SOC dashboard and a Manifest V3 Chrome extension. It combines Supabase-backed personal rules with ingested threat intelligence, live reputation checks, hashed incident logging, and downloadable analytics reports.

## Implemented Features

### Threat checking

- Evaluates a requested hostname against the signed-in user's personal allowlist and blocklist first.
- Checks the active global blocklist.
- Uses AbuseIPDB reputation data when an API key and daily quota are available.
- Blocks entries with scores of 85 or higher and marks scores of 50–84 as suspicious.
- Rejects malformed and private/loopback hostnames.
- Stores incident records with an SHA-256 hostname hash rather than the plain hostname.

### Chrome extension

- Loads the current global and personal blocklists as dynamic declarativeNetRequest rules.
- Syncs threat data every six hours and supports a manual sync from the popup.
- Performs a live navigation check through `POST /api/check`.
- Redirects blocked main-frame navigation to an in-extension warning page.
- Supports enable/disable protection and stores a dashboard-issued RS256 JWT locally.
- Includes a sample static block rule for `malware-test.com`.

### Dashboard

- Overview cards for blocked events, 24-hour activity, protected devices, and response latency.
- Recent incident history and 24-hour activity chart.
- Threat analytics for the last 30 days, including categories, TLDs, sources, and weekly trends.
- PDF export for analytics data.
- Personal domain blocklists and allowlists.
- RS256 extension token provisioning and revocation.
- Feed status and account privacy/preferences.

### Threat intelligence ingestion

- A Vercel cron job runs feed ingestion daily at 02:00 UTC.
- URLhaus, Firehol Level 1, and Emerging Threats feeds are parsed into the global blocklist.
- Entries are deduplicated by type and value and expire after 48 hours unless refreshed.
- Feed runs are recorded in the audit log.
- A CISA KEV ingestion hook is present, but the current CISA parser does not yet return entries.

## Architecture

```text
Chrome MV3 extension
        |
        | RS256 JWT
        v
Next.js API routes ----------------> Supabase PostgreSQL
        |                              |- auth and users
        |                              |- row-level security
        |                              |- global/user rules
        |                              |- incidents and audit log
        v
AbuseIPDB / scheduled threat feeds
```

The web application and API are built with Next.js App Router and React. Supabase provides authentication, PostgreSQL storage, and row-level security. Upstash support code is included for rate limiting, although the Redis limiter is not currently wired into the `/api/check` route.

## Tech Stack

- Next.js 16 and React 19
- TypeScript
- Tailwind CSS 4
- Supabase Auth and PostgreSQL
- RS256 JWT signing with JOSE
- Chrome Manifest V3 and declarativeNetRequest
- Recharts
- jsPDF and html2canvas
- Lucide React and Sonner
- Vercel Cron

## Prerequisites

- Node.js 20 or newer
- npm
- A Supabase project
- An Upstash Redis database, if using the included rate-limiter code
- An AbuseIPDB API key for live reputation enrichment
- Chrome or Chromium for local extension testing

## Local Setup

### 1. Install dependencies

```bash
npm install
```

### 2. Configure Supabase

Create a Supabase project and run `supabase/schema.sql` in the Supabase SQL editor.

Create `.env.local` from the provided example:

```bash
cp .env.local.example .env.local
```

Set:

```dotenv
NEXT_PUBLIC_SUPABASE_URL=https://your-project.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=your-anon-key
SUPABASE_SERVICE_ROLE_KEY=your-service-role-key

UPSTASH_REDIS_REST_URL=https://your-instance.upstash.io
UPSTASH_REDIS_REST_TOKEN=your-upstash-token

JWT_PRIVATE_KEY="-----BEGIN PRIVATE KEY-----\n...\n-----END PRIVATE KEY-----"
JWT_PUBLIC_KEY="-----BEGIN PUBLIC KEY-----\n...\n-----END PUBLIC KEY-----"

CRON_SECRET=your-cron-secret
ABUSEIPDB_API_KEY=your-abuseipdb-key
```

Generate the RS256 key pair with:

```bash
node scripts/generate-keys.mjs
```

Copy the printed PEM values into `.env.local`. Do not commit the private key.

### 3. Start the web application

```bash
npm run dev
```

Open `http://localhost:3000`, create an account, and sign in.

### 4. Load the extension

Before loading the extension for local use, update `API_BASE_URL` in `extension/background/service-worker.js` if the web application is not running at `http://localhost:3000`.

Then:

1. Open `chrome://extensions`.
2. Enable **Developer mode**.
3. Choose **Load unpacked**.
4. Select the repository's `extension` directory.
5. Open the dashboard at `/dashboard/tokens`.
6. Issue a token and paste it into the extension popup.

For production, change the API base URL to the deployed HTTPS application and package the `extension` directory for distribution.

## Scripts

```bash
npm run dev      # Start the Next.js development server
npm run build    # Create a production build
npm start        # Start the production server
npm run lint     # Run ESLint
```

## API

Extension endpoints require an RS256 JWT:

```http
Authorization: Bearer <extension-token>
```

| Method | Path | Purpose |
| --- | --- | --- |
| `POST` | `/api/check` | Evaluate a hostname against personal and global rules |
| `GET` | `/api/snapshot` | Fetch global and personal blocklist entries for extension sync |
| `POST` | `/api/incidents/log` | Record an incident decision |
| `GET/POST` | `/api/tokens` | List or issue tokens for the authenticated session |
| `POST` | `/api/cron/ingest-feeds` | Run scheduled threat-feed ingestion |

Example hostname-check response:

```json
{
  "decision": "blocked",
  "reason": "malware",
  "threat_score": 95,
  "source": "global_blocklist:urlhaus",
  "ttl": 86400
}
```

## Scheduled Jobs

`vercel.json` configures:

- Feed ingestion at `02:00 UTC` daily.
- Cleanup at `03:00 UTC` every Sunday.

The cron routes require `CRON_SECRET` in production.

## Project Structure

```text
extension/             Chrome Manifest V3 extension
scripts/               Key-generation utility
src/app/               Next.js pages and API routes
src/components/        Dashboard, landing-page, and shared UI
src/lib/               Auth, feed ingestion, checks, Supabase, and utilities
supabase/schema.sql    Database schema and row-level security policies
```

## Privacy and Security Notes

- Incident records store hashed hostnames and TLDs, not the original hostname.
- Extension JWTs are valid for 365 days and can be revoked from the dashboard.
- Dashboard data is separated by Supabase row-level security.
- API and incident writes use the configured server-side Supabase service role.
- The `/api/check` route validates JWT signatures and checks database revocation status.

## License

No license file is currently included. All rights are reserved unless a license is added.
