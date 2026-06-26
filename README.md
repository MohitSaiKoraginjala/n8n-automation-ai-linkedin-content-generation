# n8n Automation - AI LinkedIn Content Generation

## Project Overview

This repository contains an n8n workflow that generates professional LinkedIn marketing posts using OpenAI. The workflow reads content topics from Google Sheets, generates structured posts through an AI prompt, and sends the generated content to Telegram for review.

## Business Problem

Creating regular LinkedIn content manually is repetitive and time-consuming. Businesses need a consistent way to turn simple content topics into professional posts without writing each post from scratch.

## Solution

The automation performs the following:

1. Starts the workflow manually from n8n.
2. Reads LinkedIn content topics from Google Sheets.
3. Sends each topic to OpenAI using a predefined marketing prompt.
4. Generates a LinkedIn post with:
   - Hook
   - Problem
   - Solution
   - Call-to-Action
5. Sends the generated post to Telegram for review before publishing.

## Workflow

```text
Manual Trigger
   ↓
Google Sheets - Get Topics
   ↓
OpenAI - Generate LinkedIn Post
   ↓
Telegram - Send Post for Review
```

## Tools Used

- n8n
- Google Sheets
- OpenAI
- Telegram Bot API

## Repository Structure

```text
n8n-automation-ai-linkedin-content-generation/
│
├── README.md
├── workflow/
│   └── ai-linkedin-content-generation-workflow.template.json
│
├── docs/
│   └── workflow-documentation.docx
│
├── screenshots/
│   ├── 01-workflow-overview.png
│   ├── 02-google-sheets-configuration.png
│   ├── 03-google-sheets-topics.png
│   ├── 04-openai-prompt-configuration.png
│   ├── 05-telegram-node.png
│   └── 06-telegram-output.png
│
└── .gitignore
```

## Screenshots

### Workflow Overview

![Workflow Overview](screenshots/01-workflow-overview.png)

### Google Sheets Configuration

![Google Sheets Configuration](screenshots/02-google-sheets-configuration.png)

### Google Sheets Topics

![Google Sheets Topics](screenshots/03-google-sheets-topics.png)

### OpenAI Prompt Configuration

![OpenAI Prompt Configuration](screenshots/04-openai-prompt-configuration.png)

### Telegram Node

![Telegram Node](screenshots/05-telegram-node.png)

### Telegram Output

![Telegram Output](screenshots/06-telegram-output.png)

## Setup Notes

Before importing the workflow into n8n, configure the following credentials in your own n8n instance:

- Google Sheets OAuth credential
- OpenAI API credential
- Telegram Bot credential
- Telegram Chat ID

The workflow JSON is provided as a safe template. Private values such as credentials, spreadsheet links, internal IDs, and Telegram chat IDs have been removed or replaced with placeholders.

## Documentation

The workflow reference document is available here:

```text
docs/workflow-documentation.docx
```

## Status

Completed as an n8n automation project.
