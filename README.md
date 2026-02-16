<div align="center">

# ⚡ SocialPulse

### Multi-Platform Social Media Intelligence Pipeline

[![Python](https://img.shields.io/badge/Python-3.9+-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://python.org)
[![Platforms](https://img.shields.io/badge/Platforms-5-blueviolet?style=for-the-badge&logo=buffer&logoColor=white)](#-supported-platforms)
[![License](https://img.shields.io/badge/License-Proprietary-red?style=for-the-badge&logo=creativecommons&logoColor=white)](#-license)
[![Status](https://img.shields.io/badge/Status-Production-brightgreen?style=for-the-badge&logo=statuspage&logoColor=white)](#)

**SocialPulse** is a production-grade, config-driven data pipeline that aggregates social media metrics from **5 major platforms** in parallel — with automatic failover across multiple API providers, atomic data persistence, and built-in summary analytics.

[Features](#-key-features) · [Architecture](#-architecture) · [How It Works](#-how-it-works) · [Platforms](#-supported-platforms) · [Quick Start](#-quick-start)

---

</div>

## 🎯 What Problem Does This Solve?

Tracking social media performance across Facebook, Instagram, X (Twitter), YouTube, and LinkedIn for **hundreds of profiles** is a nightmare when done manually. SocialPulse automates the entire workflow:

| Pain Point | SocialPulse Solution |
|---|---|
| 🐌 Sequential API calls for 100+ profiles | ⚡ **Parallel fetching** with configurable thread pools |
| 💀 One API quota exceeded = pipeline fails | 🔄 **Auto-failover** across Supermetrics → BrightData → Apify |
| 📉 Partial writes corrupt CSV files | 🛡️ **Atomic writes** — temp file → rename, zero corruption |
| 🔢 Manual engagement calculations | 📊 **Automated summary** with view-based bucketing |
| ⏱️ Hours of copy-paste to Google Sheets | 📋 **Direct Google Sheets sync** with multi-tab output |

---

## 🏗️ Architecture

<div align="center">

<img src="assets/architecture.svg" alt="SocialPulse Architecture" width="100%"/>

<br/>
<sub><i>End-to-end pipeline: from profile links in Google Sheets to enriched analytics output</i></sub>

</div>

---

## ✨ Key Features

<table>
<tr>
<td width="50%">

### 🚀 High-Performance Parallel Engine
- **ThreadPoolExecutor** with per-platform worker config
- Facebook & Instagram run **sequentially** (shared API limits), but in parallel with YouTube, X, LinkedIn
- Configurable workers: `fb: 10`, `ig: 10`, `x: 45`, `yt: 1`, `li: 20`

</td>
<td width="50%">

### 🔄 Multi-Provider Failover
- **Supermetrics** → primary for FB/IG data
- **BrightData** → automatic fallback with snapshot polling
- **Apify Actors** → X and LinkedIn extraction
- **YouTube Data API** → quota-optimized with 7-key rotation

</td>
</tr>
<tr>
<td>

### 🛡️ Fault-Tolerant Data Persistence
- **Atomic CSV writes** — write to `.tmp`, then `os.replace()`
- CSV always saved **before** attempting Google Sheets push
- Sheets write isolated with retry logic (`retries=2, delay=2s`)
- Pipeline never crashes on Sheets API failure

</td>
<td>

### 📊 Built-in Summary Analytics
- **Engagement aggregation** per profile (likes + comments + shares)
- **View-based bucketing** (0-1k, 1k-5k, ... 100M+)
- Date-range filtering with configurable windows
- Cross-platform summary export to Google Sheets

</td>
</tr>
<tr>
<td>

### 🎬 Reel & Video Enrichment
- Auto-detects reels/videos missing view counts
- Fetches view data via **BrightData video datasets**
- Enriches Instagram reels + Facebook videos/reels
- Parallel enrichment post main data fetch

</td>
<td>

### ⚙️ Config-Driven Everything
- **`params.yaml`** — API keys, date range, platform toggles, worker counts
- **`summary_params.yaml`** — column mappings, I/O sheet config
- Enable/disable any platform with a single boolean
- Zero code changes needed for different campaigns

</td>
</tr>
</table>

---

## 🌐 Supported Platforms

<div align="center">

| Platform | Data Collected | API Provider(s) | Metrics |
|:---:|---|---|---|
| 📘 **Facebook** | Posts, Reels, Videos | Supermetrics + BrightData | Reactions, Comments, Shares, Views, Followers |
| 📸 **Instagram** | Posts, Reels | Supermetrics + BrightData | Likes, Comments, Views, Followers |
| 🐦 **X (Twitter)** | Tweets, Media | Apify Actors | Likes, Shares, Comments, Reach, Followers |
| ▶️ **YouTube** | Videos, Shorts | YouTube Data API v3 | Views, Likes, Comments, Subscribers, Duration |
| 💼 **LinkedIn** | Posts, Articles | Apify Actors | Likes, Comments, Shares, Post Type |

</div>

---

## 🔧 How It Works

```
┌─────────────────────────────────────────────────────────────────┐
│                    SocialPulse Pipeline Flow                     │
└─────────────────────────────────────────────────────────────────┘

 STEP 1 ─ INPUT                STEP 2 ─ FETCH              STEP 3 ─ OUTPUT
 ┌──────────────┐         ┌─────────────────────┐     ┌──────────────────┐
 │ Google Sheet  │────────▶│  Parallel Fetchers  │────▶│  Atomic CSV      │
 │ (Profile URLs │         │  ┌─── FB ─────┐     │     │  Google Sheets   │
 │  Channel IDs  │         │  ├─── IG ─────┤     │     │  Status Reports  │
 │  Names)       │         │  ├─── X  ─────┤     │     └──────────────────┘
 └──────────────┘         │  ├─── YT ─────┤     │              │
                           │  └─── LI ─────┘     │              ▼
                           └─────────────────────┘     STEP 4 ─ ENRICH
                                                       ┌──────────────────┐
                                                       │  Reel/Video View │
                                                       │  Enrichment via  │
                                                       │  BrightData      │
                                                       └──────────────────┘
                                                                │
                                                                ▼
                                                       STEP 5 ─ ANALYZE
                                                       ┌──────────────────┐
                                                       │  Summary Engine  │
                                                       │  Bucketing       │
                                                       │  Aggregation     │
                                                       └──────────────────┘
```

### Detailed Execution Flow

1. **📥 Input Loading** — Reads profile links and channel IDs from a Google Sheet via the Sheets API
2. **🔀 Parallel Dispatch** — Submits platform fetchers to a `ThreadPoolExecutor(max_workers=5)`
3. **🔄 Smart Failover** — If Supermetrics returns HTTP ≠ 200, auto-falls back to BrightData snapshot polling
4. **🐦 X/Twitter Fetching** — Generates daily UTC query windows, dispatches to Apify actors
5. **▶️ YouTube Optimization** — Uses `playlistItems.list` (1 quota unit/page) with early stop on old videos + 7-key rotation
6. **💾 Atomic Persistence** — Writes CSV via temp file → `os.replace()`, then attempts Google Sheets (non-blocking)
7. **🎬 View Enrichment** — Detects reels/videos with missing views, fetches via BrightData video datasets
8. **📊 Summary Analytics** — Computes per-profile engagement, view buckets (16 ranges), and exports to Sheets

---

## 📁 Project Structure

```
SocialPulse/
│
├── main.py                    # 🚀 Primary orchestrator — parallel fetch + output
├── main_reels.py              # 🎬 Facebook reels-specific pipeline
├── summary.py                 # 📊 Summary analytics engine (aggregation + bucketing)
│
├── components/
│   ├── google_api.py          # 📋 Google Sheets read/write via gspread
│   ├── fb_ig.py               # 📘📸 Facebook + Instagram fetchers (Supermetrics + BrightData)
│   ├── brightdata.py          # 🌐 BrightData snapshot API client
│   ├── youtube.py             # ▶️ YouTube Data API v3 (playlist + search methods)
│   ├── twitter.py             # 🐦 X/Twitter via Apify actors
│   ├── linkedin.py            # 💼 LinkedIn via Apify actors
│   ├── ig_reel.py             # 📸 Instagram reel view enrichment
│   ├── fb_video_reel.py       # 📘 Facebook video/reel view enrichment
│   ├── fb_reels.py            # 📘 Facebook reels standalone fetcher
│   └── redirect_url.py        # 🔗 Facebook URL redirect resolver
│
├── credentials/               # 🔑 Google service account JSON (gitignored)
├── params.yaml                # ⚙️ Main pipeline configuration
├── summary_params.yaml        # 📊 Summary analytics configuration
└── assets/
    └── architecture.svg       # 🏗️ Architecture diagram
```

---

## 🚀 Quick Start

### Prerequisites

- **Python 3.9+**
- API keys for: Supermetrics, BrightData, Apify, YouTube Data API
- Google Cloud service account with Sheets API enabled

### 1️⃣ Clone & Install

```bash
git clone https://github.com/shanskarBansal/SocialPulse.git
cd SocialPulse
pip install -r requirements.txt
```

### 2️⃣ Configure

Edit `params.yaml`:

```yaml
# API Keys
service_account: credentials/your-service-account.json
supermetrics_api: YOUR_SUPERMETRICS_KEY
brightdat_api: YOUR_BRIGHTDATA_KEY
apify_api: YOUR_APIFY_KEY

# Date Range
start_date: 2026-02-01
end_date: 2026-02-15

# Google Sheets I/O
input_sheet_id: YOUR_INPUT_SHEET_ID
input_tab_name: Partner
output_sheet_id: YOUR_OUTPUT_SHEET_ID

# Toggle Platforms (true/false)
data_require:
  fb: true
  ig: true
  x: true
  yt: true
  li: true

# Worker Threads per Platform
worker:
  fb: 10
  ig: 10
  x: 45
  yt: 1
  li: 20
  fb_reel: 2
```

### 3️⃣ Run

```bash
# Main pipeline — fetches all enabled platforms in parallel
python main.py

# Facebook reels only
python main_reels.py

# Generate summary analytics
python summary.py
```

---

## 📊 Output Format

### Data Output (per platform)

| Column | Description |
|---|---|
| `Post ID` | Unique post/video identifier |
| `Link to post` | Direct URL to the content |
| `Created time` | Post publication timestamp |
| `Content type` | post / reel / video / story |
| `Reactions` / `Likes` | Engagement: like count |
| `Comments` | Engagement: comment count |
| `Post shares` / `Shares` | Engagement: share count |
| `views` | Video/reel view count (enriched) |
| `Page followers` / `Followers` | Profile follower count at extraction |
| `Name` | Profile display name |
| `Extract_Date` | Pipeline execution timestamp |

### Status Output (per profile)

| Column | Description |
|---|---|
| `Profile` | Input profile URL |
| `Name` | Profile display name |
| `Status` | `sm done 45` / `bd done 30` / `error: ...` |
| `Records` | Number of posts fetched |
| `Start date` | Earliest post date in batch |
| `End date` | Latest post date in batch |

### Summary Analytics Output

| Metric | Description |
|---|---|
| `post_count` | Total posts in date range |
| `posts_count_with_view` | Posts that have view data |
| `Followers` | Max follower count |
| `total_engagement` | Sum of likes + comments + shares |
| `total_views` | Aggregate view count |
| `0k-1k` ... `100M+` | View-based bucket distribution |

---

## 🔑 API Provider Details

<details>
<summary><b>📊 Supermetrics (Primary — FB & IG)</b></summary>

- Used for Facebook Page Data (`FBPD`) and Instagram Profile Data (`IGPD2`)
- Fetches in 15-day intervals to handle API pagination
- Returns post-level data with engagement metrics
- Fallback triggers on HTTP ≠ 200

</details>

<details>
<summary><b>🌐 BrightData (Fallback + Enrichment)</b></summary>

- **Snapshot-based** — trigger collection, poll for results
- Used as fallback when Supermetrics fails
- Provides reel/video view counts for enrichment
- Polling interval: 15 seconds
- Dataset IDs configured per content type

</details>

<details>
<summary><b>🤖 Apify (X/Twitter & LinkedIn)</b></summary>

- Runs pre-built **Actors** for data extraction
- Twitter: generates daily UTC query windows with `-filter:replies`
- LinkedIn: deep scrape with `scrapeUntil` date boundary
- Configurable memory allocation per actor run

</details>

<details>
<summary><b>▶️ YouTube Data API v3 (YouTube)</b></summary>

- **Quota-optimized**: uses `playlistItems.list` (1 unit/page) instead of `search.list` (100 units/page)
- Early termination when reaching videos older than start date
- **7-key rotation** — automatically cycles through API keys on quota exhaustion
- ISO 8601 duration parsing for video length

</details>

---

## ⚡ Performance & Reliability

| Feature | Implementation |
|---|---|
| **Concurrency** | `ThreadPoolExecutor` with 5 top-level workers + per-platform pools |
| **Failover** | Supermetrics → BrightData → Apify (automatic, no manual intervention) |
| **Data Safety** | Atomic CSV writes via temp file + `os.replace()` |
| **Sheets Resilience** | Retry with exponential backoff; CSV always saved regardless of Sheets status |
| **YouTube Quota** | Playlist-based fetching (1 unit/page) + 7-key rotation (~70K daily capacity) |
| **Error Isolation** | Each platform fetcher is exception-wrapped; one failure doesn't affect others |

---

## 🛠️ Tech Stack

<div align="center">

| Layer | Technology |
|:---:|---|
| **Language** | Python 3.9+ |
| **Concurrency** | `concurrent.futures.ThreadPoolExecutor` |
| **Data** | Pandas, NumPy |
| **APIs** | Supermetrics, BrightData, Apify, YouTube Data API v3 |
| **Google** | gspread, google-api-python-client, oauth2client |
| **Config** | PyYAML |
| **HTTP** | requests, urllib3 (retry + connection pooling) |

</div>

---

## 📝 Configuration Reference

<details>
<summary><b>params.yaml — Full Reference</b></summary>

```yaml
# ─── Authentication ───
service_account: credentials/sa.json    # Google service account JSON path
supermetrics_api: ""                     # Supermetrics enterprise API key
brightdat_api: ""                        # BrightData API token
apify_api: ""                            # Apify API token

# ─── Date Window ───
start_date: 2026-02-01                   # Fetch posts from this date
end_date: 2026-02-15                     # Fetch posts until this date

# ─── Google Sheets ───
input_sheet_id: ""                       # Sheet with profile links
input_tab_name: Partner                  # Tab name in input sheet
output_sheet_id: ""                      # Sheet for output data

# ─── Platform Toggles ───
data_require:
  fb: true                               # Enable Facebook
  ig: true                               # Enable Instagram
  x: false                               # Enable X/Twitter
  yt: true                               # Enable YouTube
  li: false                              # Enable LinkedIn

# ─── Worker Threads ───
worker:
  fb: 10                                 # Facebook concurrent workers
  ig: 10                                 # Instagram concurrent workers
  x: 45                                  # X/Twitter concurrent workers
  yt: 1                                  # YouTube workers (limited by quota)
  li: 20                                 # LinkedIn concurrent workers
  fb_reel: 2                             # Facebook reel enrichment workers
```

</details>

<details>
<summary><b>summary_params.yaml — Full Reference</b></summary>

```yaml
# ─── I/O ───
input_sheet_id: ""                       # Sheet containing raw data
output_sheet_id: ""                      # Sheet for summary output

# ─── Date Window ───
start_date: 2025-01-01
end_date: 2026-12-31

# ─── Platform Toggles ───
fb: true
ig: true
x: false
yt: true

# ─── Column Mappings ───
fb_columns: ['Reactions','Comments','Post shares','Page followers','views','Name']
ig_columns: ['Likes', 'Comments', 'Profile followers','views','Name']
x_columns:  ['Likes', 'Shares', 'Comments', 'Followers','Engagement','Total_Reach','Name']
yt_columns: ['likes', 'comments','subscribers','views','name']

# ─── Tab Names ───
fb_in_tab: FB
fb_out_tab: FB_SUMMARY
ig_in_tab: IG
ig_out_tab: IG_SUMMARY
x_in_tab: X
x_out_tab: X_SUMMARY
yt_in_tab: YT
yt_out_tab: YT_SUMMARY
```

</details>

---

## 🤝 Contributing

This is a proprietary project. For access or collaboration inquiries, please reach out via [GitHub](https://github.com/shanskarBansal).

---

## 📄 License

This project is **proprietary software**. All rights reserved. Unauthorized copying, modification, or distribution is strictly prohibited.

---

<div align="center">

**Built with ❤️ by [Shanskar Bansal](https://github.com/shanskarBansal)**

⭐ Star this repo if you find it interesting!

</div>

