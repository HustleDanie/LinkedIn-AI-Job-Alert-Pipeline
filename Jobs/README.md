# LinkedIn AI Job Alert Pipeline

An automated n8n workflow that scrapes LinkedIn for remote AI/ML/automation internships across 6 countries every 12 minutes, deduplicates results, scores them with AI, and sends qualifying jobs to Telegram.

## Workflow

![n8n Workflow](images/workflow.png)

## Telegram Alert Example

![Telegram Alert](images/telegram-alert.jpg)

## Architecture

```
Schedule Trigger (every 12 min)
  -> Generate 18 search combos (3 keywords x 6 countries)
  -> Apify LinkedIn Jobs Scraper (per-country geoId + residential proxies)
  -> Fetch Dataset Items
  -> Flatten, Normalize & Filter (AI-related + remote + internship + <24hrs)
  -> Read Dedup Sheet (Google Sheets)
  -> Filter out already-seen jobs
  -> IF has new jobs
    -> AI Job Scorer (GPT-4o-mini, structured output)
    -> Parse Score Result
    -> IF score >= 6
      -> TRUE: Log to Google Sheets -> Format Message -> Send Telegram Alert
      -> FALSE: Log to Google Sheets (dedup only)
```

## Features

- **6 Countries**: UK, USA, Canada, Nigeria, South Africa, Ghana (LinkedIn geoId targeting + country-specific residential proxies)
- **3 Search Keywords**: AI automation intern, machine learning intern remote, AI engineer intern remote
- **4-Layer Post-Scrape Filtering**:
  1. Must be AI/ML/automation related (keyword match on title + description)
  2. Must be posted within 24 hours
  3. Must be internship/entry-level
  4. Must be remote
- **Company Size Filter**: Small companies and startups only (1-200 employees)
- **AI Scoring**: GPT-4o-mini scores each job 1-10 against candidate profile with structured JSON output
- **Deduplication**: Google Sheets-based tracking prevents duplicate alerts
- **Rich Telegram Alerts**: Formatted messages with score, job details, reasoning, and apply link
- **Sort by Date**: Results sorted newest-first to catch low-visibility postings

## Target Profile

- Recent BSc Computer Science graduate
- Seeking remote internships in AI automation, agentic AI, AI/ML engineering
- Skills: Python, JavaScript, AI/ML fundamentals, API integration, workflow automation
- Target countries: UK, USA, Canada, Nigeria, South Africa, Ghana

## Tech Stack

- **n8n Cloud** - Workflow automation platform
- **Apify** - LinkedIn job scraping (cryptosignals~linkedin-jobs-scraper)
- **OpenAI GPT-4o-mini** - Job relevance scoring
- **Google Sheets** - Deduplication and job logging
- **Telegram Bot API** - Job alert notifications

## Workflow Nodes (17 total)

| # | Node | Type |
|---|------|------|
| 1 | Schedule Every 20min | Schedule Trigger |
| 2 | Generate Search Combos | Code |
| 3 | Run Apify LinkedIn Scraper | HTTP Request |
| 4 | Fetch Dataset Items | HTTP Request |
| 5 | Flatten and Normalize Jobs | Code |
| 6 | Read Dedup Sheet | Google Sheets |
| 7 | Filter New Jobs | Code |
| 8 | Has New Jobs? | IF |
| 9 | AI Job Scorer | AI Agent |
| 10 | OpenAI Chat Model | LM Chat OpenAI |
| 11 | Structured Output Parser | Output Parser |
| 12 | Parse Score Result | Code |
| 13 | Score >= 6? | IF |
| 14 | Log Scored Job | Google Sheets |
| 15 | Format Telegram Message | Code |
| 16 | Send Telegram Alert | Telegram |
| 17 | Log Rejected to Dedup | Google Sheets |

## Setup

1. Import `workflow.json` into your n8n instance
2. Configure credentials:
   - **Apify API Token** (HTTP Query Auth)
   - **OpenAI API Key**
   - **Google Sheets OAuth2**
   - **Telegram Bot Token**
3. Create a Google Sheet with a "JobLog" tab and headers: `job_id`, `title`, `company`, `location`, `url`, `source`, `relevance_score`, `categories`, `reason`, `found_at`, `sent_to_telegram`
4. Set your Telegram chat ID in the Send Telegram Alert node
5. Activate the workflow

## n8n Instance

- **Workflow ID**: `OLquh7S7nAX8Pwm3`
- **Instance**: n8n Cloud
