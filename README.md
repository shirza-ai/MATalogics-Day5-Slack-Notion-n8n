# MATalogics Day 5 — Slack & Notion Automation

**Developed by:** Shirza Shahjahan

## Project Overview

This project demonstrates three practical business automation workflows developed using n8n, Slack, Notion, Google Forms and Google Sheets.

## Workflow I — Automated Task Notification

Automatically sends a Slack notification whenever a new task is created in Notion.

- Dynamic task details
- Priority and due date
- Assignee and status
- Direct Notion page link

## Workflow II — Automated Client Onboarding

Automatically creates a dedicated Slack channel when a new client is added to Notion and notifies the team through #client-updates.

- Dynamic client data extraction
- Automatic channel name generation
- Automated Slack channel creation
- Team notification

## Workflow III — Automated Student Registration

Automatically transfers student registrations from Google Forms through Google Sheets and n8n into a Notion database.

- Dynamic field mapping
- Email validation
- Course validation
- Registration status management

## Technologies Used

- n8n Cloud
- Slack API
- Notion API
- Google Forms
- Google Sheets
- JavaScript
- JSON
- OAuth 2.0

## Testing Results

All three workflows were successfully tested in n8n, with 14 nodes executed successfully across the three workflows.

## Implementation

Import the corresponding workflow JSON into n8n, configure your own credentials and select the required databases and channels.

## Author

Shirza Shahjahan  
MATalogics AI Automation Internship — Day 5
