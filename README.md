# AI-Proposal-Generator-using-n8n

This project is an AI-powered proposal generation workflow designed for freelancers, agencies, and automation engineers who want to generate personalized client proposals automatically.

The workflow listens for new job requests from Google Sheets, reads the client’s project description, compares it with a portfolio library, selects the most relevant project examples, and generates a short human-like proposal using AI.

Finally, the generated proposal is sent by email for quick review or direct use.

## Features

- Detects new client requests from Google Sheets
- Reads and normalizes project/job descriptions
- Fetches active portfolio items from a portfolio library
- Matches the most relevant portfolio projects to the request
- Uses AI to generate short personalized proposals
- Extracts subject, proposal text, and client questions in JSON format
- Sends the final proposal through Gmail automatically

## Use Case

This workflow is useful for:

- Upwork proposal automation
- Freelancer client response systems
- Agency proposal generation
- Portfolio-based client pitching
- Fast response to inbound leads

## Tech Stack

- n8n
- OpenAI
- Google Sheets
- Gmail
- JavaScript

## Workflow Summary

1. A new row is added in Google Sheets
2. The workflow reads the latest job request
3. Client fields are normalized
4. Active portfolio items are loaded
5. Job description and portfolio are combined into one prompt
6. AI generates a personalized proposal
7. JSON output is parsed safely
8. The final proposal is emailed automatically
