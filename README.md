# Obsidian Archive Engine - Production Setup

A production-ready n8n workflow system for archiving web content to Obsidian with AI-powered summarization and tagging.

## Architecture Overview

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                           ENTRY POINTS                                       │
├─────────────────┬─────────────────┬─────────────────────────────────────────┤
│  Manual Webhook │   RSS Feed      │         CSV Import                       │
│  /takedown      │   (hourly)      │         /csv-import                      │
└────────┬────────┴────────┬────────┴──────────────┬──────────────────────────┘
         │                 │                       │
         └─────────────────┴───────────────────────┘
                           │
                           ▼
              ┌────────────────────────┐
              │   Normalize Input      │
              │   (add job_id, etc)    │
              └───────────┬────────────┘
                          │
                          ▼
              ┌────────────────────────┐
              │   Check Duplicate      │◄──────── PostgreSQL
              │   (dedupe by URL)      │
              └───────────┬────────────┘
                          │
            ┌─────────────┴─────────────┐
            │                           │
            ▼                           ▼
    ┌──────────────┐          ┌──────────────────┐
    │  New URL     │          │  Duplicate       │
    │  → Scrape    │          │  → Log & Skip    │
    └──────┬───────┘          └──────────────────┘
           │
           ▼
    ┌──────────────────┐
    │  Jina.ai Scrape  │──────► On Error: Log & Retry
    │  (3 retries)     │
    └──────┬───────────┘
           │
           ▼
    ┌──────────────────┐
    │  AI Summarizer   │──────► On Error: Log & Continue
    │  (GPT-4o)        │
    └──────┬───────────┘
           │
           ▼
    ┌──────────────────┐
    │  AI Tagger       │──────► On Error: Use "untagged"
    │  (GPT-4o-mini)   │
    └──────┬───────────┘
           │
           ▼
    ┌──────────────────┐
    │  Build Markdown  │
    │  (frontmatter)   │
    └──────┬───────────┘
           │
           ▼
    ┌──────────────────┐
    │  Send to         │──────► On Error: Log & Retry
    │  Obsidian REST   │
    └──────┬───────────┘
           │
           ▼
    ┌──────────────────┐
    │  Log Success     │──────► PostgreSQL
    └──────────────────┘
```

## Components

### 1. Main Workflow (`obsidian_archive_engine_production.json`)
The primary workflow with full error handling and logging.

**Features:**
- Duplicate detection via PostgreSQL
- 3x retry on transient failures (scrape, AI, Obsidian)
- Graceful degradation (continues even if tagging fails)
- Job ID tracking for debugging
- Webhook response with success/failure status

### 2. Retry Workflow (`archive_engine_retry.json`)
Automatically retries failed items.

**Features:**
- Runs every 6 hours (configurable)
- Manual trigger available at `/retry-failed`
- Max 3 retry attempts per item
- 30-minute cooldown before retry eligible
- Marks resolved on success

### 3. Monitoring API (`archive_engine_monitoring.json`)
Exposes statistics and health checks.

**Endpoints:**
- `GET /archive-stats` - Processing statistics
- `GET /archive-health` - System health check

## Database Schema

### Tables

| Table | Purpose |
|-------|---------|
| `processed_urls` | Successfully processed URLs and duplicates |
| `processing_errors` | Failed processing attempts |
| `workflow_stats` | Aggregated daily statistics |

### Views

| View | Purpose |
|------|---------|
| `recent_activity` | Combined success/error feed |
| `daily_summary` | Per-day statistics by source |
| `unresolved_errors` | Current failures needing attention |

## Setup Instructions

### Prerequisites

1. **n8n** (v1.0+) running and accessible
2. **PostgreSQL** (v12+) for logging
3. **Obsidian** with REST API plugin enabled
4. **OpenRouter** account with API key

### Step 1: Database Setup

```bash
# Connect to your PostgreSQL instance
psql -h your-host -U your-user -d your-database

# Run the schema file
\i archive_engine_schema.sql
```

### Step 2: n8n Credentials

Create the following credentials in n8n:

1. **PostgreSQL** (`Archive Engine DB`)
   - Host: your-postgres-host
   - Database: your-database
   - User: your-user
   - Password: your-password

2. **OpenRouter API** (already exists as `OpenRouter account`)
   - Verify API key is valid

### Step 3: Import Workflows

1. Go to n8n → Workflows → Import
2. Import in this order:
   - `obsidian_archive_engine_production.json`
   - `archive_engine_retry.json`
   - `archive_engine_monitoring.json`

### Step 4: Update Configuration

In the main workflow, update these values:

```javascript
// Obsidian REST API endpoint
"http://192.168.212.11:27123/vault/Reference/"

// Obsidian API token
"Bearer 0796f558aedae9e578711dacd10812f0e9d7740c7caffec3ed293e8af969ef96"

// RSS Feed URL (if different)
"https://boingboing.net/feed"
```

### Step 5: Activate Workflows

1. Activate **Monitoring API** first (for health checks)
2. Activate **Main Workflow**
3. Activate **Retry Workflow**

## Usage

### Manual Archive

```bash
curl "http://your-n8n:5678/webhook/takedown?url=https://example.com/article&title=My%20Article"
```

### CSV Import (Instapaper Export)

```bash
curl -X POST "http://your-n8n:5678/webhook/csv-import" \
  -H "Content-Type: multipart/form-data" \
  -F "file=@instapaper-export.csv"
```

### Check Statistics

```bash
curl "http://your-n8n:5678/webhook/archive-stats" | jq
```

### Health Check

```bash
curl "http://your-n8n:5678/webhook/archive-health"
```

### Manual Retry Trigger

```bash
curl "http://your-n8n:5678/webhook/retry-failed"
```

## Error Handling Strategy

| Stage | Retry | Fallback | Logged |
|-------|-------|----------|--------|
| Scrape | 3x, 5s wait | Fail item | Yes |
| Summarize | 3x, 10s wait | Continue without summary | Yes |
| Tag | 3x, 5s wait | Use "untagged" | No |
| Obsidian | 3x, 3s wait | Fail item | Yes |

## Monitoring & Alerts

### Recommended Monitoring Setup

1. **Uptime monitoring** on `/archive-health`
2. **Alert on** `processing_errors` table growth
3. **Daily digest** from `/archive-stats`

### Sample Grafana Query

```sql
-- Error rate over time
SELECT 
  date_trunc('hour', error_at) as time,
  error_stage,
  COUNT(*) as errors
FROM processing_errors
WHERE error_at > NOW() - INTERVAL '24 hours'
GROUP BY 1, 2
ORDER BY 1;
```

## Maintenance

### Daily
- Check `/archive-stats` for anomalies
- Review unresolved errors

### Weekly
- Run `SELECT * FROM get_retry_candidates(3)` to see stuck items
- Manually resolve permanently failed items

### Monthly
- Run `SELECT cleanup_old_records(90)` to purge old data
- Review tag distribution for quality

## Troubleshooting

### "Scrape returned insufficient data"
- Jina.ai may be rate-limited
- Site may block scrapers
- Try increasing batch interval

### "AI summarization failed"
- Check OpenRouter balance
- Verify API key is valid
- Check for rate limiting

### "Failed to write to Obsidian"
- Verify Obsidian REST API is running
- Check network connectivity
- Verify bearer token

### Duplicates not being detected
- Check PostgreSQL connection
- Verify `processed_urls` table exists
- Check URL normalization

## Security Notes

1. **API Tokens**: Store in n8n credentials, not in workflow JSON
2. **Database**: Use a dedicated user with minimal permissions
3. **Network**: Consider firewall rules for Obsidian REST API
4. **Webhooks**: Consider adding authentication to webhooks

## Future Improvements

- [ ] Add Slack/Discord notifications for errors
- [ ] Implement webhook authentication
- [ ] Add PDF and YouTube support
- [ ] Create web dashboard for monitoring
- [ ] Add content deduplication (similar content detection)
