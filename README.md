# reddit-trend-analytics
Internal tool for monitoring keyword mentions and market trends across relevant subreddits using the Reddit Data API.
Stack: Python, PRAW (Python Reddit API Wrapper)

What it does:

Authenticates via Reddit OAuth 2.0 (script app type)
Searches for keyword/brand mentions across defined subreddits
Processes comment data through short-lived pipelines
Outputs anonymized trend summaries to internal dashboards

Data handling: No raw Reddit data is stored long-term. No PII collected.
