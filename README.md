# n8n Job & Internship Tracker

A practical n8n MVP that checks a public job-board API daily, filters out senior roles, scores opportunities against configurable keywords, and emails relevant matches.

## Workflow

Daily Schedule → Fetch Public Job Listings → Filter and Score Matches → Relevant Matches Only → Email Opportunity Alert

## Data source

The starter uses the public Arbeitnow Job Board API: https://www.arbeitnow.com/api/job-board-api
No API key is required for this public endpoint. Availability, coverage, and API terms can change; verify before production use.

## Import

1. Open your n8n instance.
2. Choose Workflows → Import from File.
3. Import workflows/job-internship-tracker.json.
4. Configure SMTP credentials in the Email Opportunity Alert node.
5. Configure ALERT_FROM_EMAIL and ALERT_TO_EMAIL on the n8n host.
6. Run manually and inspect the execution before activating the daily schedule.

## Configuration

Set these host environment variables:
```bash
ALERT_FROM_EMAIL=alerts@example.com
ALERT_TO_EMAIL=you@example.com
```
The Email node requires an SMTP credential configured through n8n. Never commit SMTP passwords, API keys, or credentials. Some hosted n8n plans restrict $env expressions; if blocked, set sender/recipient directly in the node and keep SMTP secrets in n8n credentials.

## Customize matching

Edit PROFILE in the Filter and Score Matches Code node:
- keywords: skills and role names to match.
- exclude: seniority terms to reject.
- locationTerms: location preferences.

Scoring is a transparent heuristic, not an ML prediction: 15 points per matched keyword, +10 preferred location, +20 internship title, capped at 100. Email threshold is 40.

## MVP limitations

- No persistent cross-run deduplication; the same listing may be emailed again on later runs.
- Arbeitnow is a general job board, not a comprehensive India-only internship feed.
- No LLM is used; matching is deterministic.
- Review listings and eligibility manually.
- Add persistent storage, additional sources, retries, and monitoring before production use.

## Security

Never commit .env files, credentials, tokens, or personal data. Use n8n credentials and host-level secret management.
