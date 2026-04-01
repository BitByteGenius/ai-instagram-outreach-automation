# AI Instagram Outreach Automation (n8n)

## Overview
This project automates Instagram outreach using n8n. It scrapes posts, filters relevant users, generates AI-powered messages, and stores results in Google Sheets.

## Workflow Steps
1. Scrape Instagram posts using Apify
2. Filter posts based on keywords (AI, startup, business, tech)
3. Remove duplicate users using Google Sheets lookup
4. Assign lead scores based on content relevance
5. Generate personalized DMs using Groq AI
6. Add delay to simulate human behavior
7. Store results in Google Sheets

## Tools Used
- n8n (automation)
- Apify (scraping)
- Groq API (AI generation)
- Google Sheets (data storage)

## Setup Instructions
1. Import workflow.json into n8n
2. Add Apify API token
3. Add Groq API key
4. Connect Google Sheets account
5. Run workflow

## Output
The system generates personalized outreach messages and logs them in Google Sheets.

## Notes
Designed to avoid spam by using delays and duplicate filtering.
