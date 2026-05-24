# music-logger

A TypeScript service that watches your Spotify playback, sends live track notifications to Discord, stores structured logs in Azure Log Analytics, and surfaces everything in a Grafana dashboard via the Azure Monitor data source.

> Built to support multiple music sources Spotify is the first. Other sources (Last.fm, Apple Music, etc.) can be added as additional pollers alongside the same pipeline.

## What it does

- Polls Spotify every 30 seconds to check what's currently playing
- Posts a Discord message when the track changes (song, artist, album art)
- Sends structured log events to **Azure Log Analytics Workspace** on every track change
- Grafana connects to Azure Monitor and queries those logs with KQL for dashboards
- Runs 24/7 on Railway so it works even when your machine is off

## Architecture

```
Spotify API
    │
    │  poll every 30s
    ▼
music-logger (Node.js / TypeScript)
    │                         │
    │ track changed            │ POST custom log event
    ▼                         ▼
Discord webhook         Azure Log Analytics Workspace
(live alerts)                 │
                              │ Azure Monitor data source (KQL)
                              ▼
                          Grafana Cloud
                          (dashboards)
```

---

## Prerequisites - accounts and resources to create

Do these in order before touching any code.

### 1. Spotify Developer App

1. Go to https://developer.spotify.com/dashboard
2. Log in and click **Create app**
3. Name it anything (e.g. `music-logger`)
4. Set the redirect URI to `http://127.0.0.1:8888/callback` (used once to get a token — `localhost` is banned by Spotify as of April 2025)
5. Copy and save your **Client ID** and **Client Secret**

### 2. Spotify Refresh Token (one-time browser flow)

Spotify uses OAuth2. You do this once to get a long-lived refresh token.

**Option A - helper script (easiest)**

After cloning and installing dependencies, run:

```bash
npx ts-node scripts/get-token.ts
```

It opens a browser, asks you to log in to Spotify, then prints your refresh token. Copy it.

**Option B - manual**

1. Visit this URL in a browser (replace `YOUR_CLIENT_ID`):
   ```
   https://accounts.spotify.com/authorize?client_id=YOUR_CLIENT_ID&response_type=code&redirect_uri=http://127.0.0.1:8888/callback&scope=user-read-currently-playing+user-read-playback-state
   ```
2. Log in and approve
3. You'll be redirected to `http://127.0.0.1:8888/callback?code=LONG_CODE` - copy the `code` value
4. Exchange it for a refresh token:
   ```bash
   curl -X POST https://accounts.spotify.com/api/token \
     -H "Content-Type: application/x-www-form-urlencoded" \
     -d "grant_type=authorization_code&code=LONG_CODE&redirect_uri=http://127.0.0.1:8888/callback&client_id=YOUR_CLIENT_ID&client_secret=YOUR_CLIENT_SECRET"
   ```
5. Copy `refresh_token` from the JSON response

### 3. Discord Webhook

1. Open your Discord server
2. **Server Settings → Integrations → Webhooks → New Webhook**
3. Pick a channel (e.g. `#spotify-log`)
4. Click **Copy Webhook URL** - looks like:
   ```
   https://discord.com/api/webhooks/NUMBERS/LONG_TOKEN
   ```
5. Save that URL

### 4. Azure Log Analytics Workspace

This is where your Spotify play events are stored. Grafana will query it.

1. Go to the **Azure Portal** → search **Log Analytics workspaces** → **Create**
2. Pick a resource group (or create one, e.g. `rg-music-logger`)
3. Name it e.g. `law-music-logger`, pick a region
4. Once created, go to the workspace → **Agents** → note the **Workspace ID** and **Primary Key**
   - These are used by the service to POST logs via the HTTP Data Collector API
5. Free tier: the first **5 GB/month** of ingestion is free - more than enough for this

> **Note:** The HTTP Data Collector API (used here) is being superseded by the Logs Ingestion API, but it is simpler to set up and still fully supported. You can migrate later.

### 5. Grafana Cloud (free tier)

1. Go to https://grafana.com and create a free account
2. Create a new stack (e.g. `jeepatel`)
3. In your stack, go to **Connections → Add new connection → Azure Monitor**
4. You will need to create an **Azure App Registration** so Grafana can authenticate to Azure:
   - In Azure Portal → **App registrations → New registration** → name it `grafana-reader`
   - Under **Certificates & secrets → New client secret** → copy the secret value
   - Note the **Application (client) ID** and **Directory (tenant) ID** from the Overview page
   - Go to your **Log Analytics workspace → Access control (IAM) → Add role assignment**
   - Assign the `Monitoring Reader` role to the `grafana-reader` app registration
5. Back in Grafana, fill in: Tenant ID, Client ID, Client Secret, Subscription ID

---

## Environment variables

Create a `.env` file in the project root (never commit this):

```env
# Spotify
SPOTIFY_CLIENT_ID=your_client_id_here
SPOTIFY_CLIENT_SECRET=your_client_secret_here
SPOTIFY_REFRESH_TOKEN=your_refresh_token_here

# Discord
DISCORD_WEBHOOK_URL=https://discord.com/api/webhooks/...

# Azure Log Analytics
AZURE_LOG_ANALYTICS_WORKSPACE_ID=xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx
AZURE_LOG_ANALYTICS_SHARED_KEY=your_primary_key_here
AZURE_LOG_TABLE_NAME=SpotifyPlayback

# App
PORT=3000
POLL_INTERVAL_MS=30000
```

Copy `.env.example` (included in the repo) and fill it in.

---

## Project structure

```
music-logger/
├── src/
│   ├── index.ts        ← main loop: polls Spotify, triggers actions
│   ├── spotify.ts      ← Spotify API client (currently playing, token refresh)
│   ├── discord.ts      ← posts track change messages to Discord webhook
│   └── azure.ts        ← sends structured log events to Log Analytics
├── scripts/
│   └── get-token.ts    ← one-time helper to get your Spotify refresh token
├── Dockerfile
├── .env.example
├── package.json
└── tsconfig.json
```

---

## Log schema (Azure)

Each track change sends a JSON object to the custom log table `SpotifyPlayback_CL`:

```json
{
  "TrackName": "Blinding Lights",
  "Artist": "The Weeknd",
  "Album": "After Hours",
  "DurationMs": 200040,
  "SpotifyTrackId": "0VjIjW4GlUZAMYd2vXMi3b",
  "AlbumArtUrl": "https://...",
  "TimestampUtc": "2026-05-24T14:32:00Z"
}
```

Azure appends `_CL` to custom table names and adds its own `TimeGenerated` column automatically.

---

## KQL queries for Grafana

Once logs are flowing into the workspace, use these as starting points in Grafana panels:

**Songs played today**
```kql
SpotifyPlayback_CL
| where TimeGenerated >= startofday(now())
| count
```

**Top 10 artists this week**
```kql
SpotifyPlayback_CL
| where TimeGenerated >= ago(7d)
| summarize Plays = count() by Artist_s
| top 10 by Plays
```

**Listening activity by hour of day**
```kql
SpotifyPlayback_CL
| extend HourOfDay = hourofday(TimeGenerated)
| summarize Plays = count() by HourOfDay
| order by HourOfDay asc
```

**Recent tracks (live table)**
```kql
SpotifyPlayback_CL
| project TimeGenerated, TrackName_s, Artist_s, Album_s
| order by TimeGenerated desc
| take 20
```

---

## Running locally

```bash
# Install dependencies
npm install

# Copy and fill in your env vars
cp .env.example .env

# Start the service
npm run dev
```

Play a song on Spotify - within 30 seconds you should see:
- A Discord message in your channel
- A log entry in Azure (check: Log Analytics workspace → Logs → query `SpotifyPlayback_CL | take 5`)

> New custom log tables take up to **10–15 minutes** to appear in Azure the very first time. After that, new rows show up within a minute or two.

---

## Deploying to Railway

1. Push the repo to GitHub
2. Go to https://railway.app → **New Project → Deploy from GitHub repo**
3. Select your `music-logger` repo
4. Railway detects the Dockerfile and builds it automatically
5. Go to **Variables** and add all your `.env` values
6. Done - the service runs 24/7

---

## Discord message format

```
🎵 Now Playing
Track:  Blinding Lights
Artist: The Weeknd
Album:  After Hours
─────────────────────
[album art thumbnail]
```

---

## Notes

- The refresh token does not expire as long as the service runs regularly. If it expires after months of inactivity, re-run `scripts/get-token.ts`.
- Spotify returns `204 No Content` when nothing is playing - the service handles this gracefully and does not log or notify.
- Azure's free 5 GB/month log ingestion is generous - a track every few minutes is well under a few MB/month.
- Free Railway tier has ~500 hours/month; for always-on you may need the $5/month hobby plan.
