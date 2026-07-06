# n8n Client Registration Automation

A simple workflow automation built with **n8n**, running locally via Docker.

This workflow demonstrates how to automate a client registration process by collecting form submissions, storing them in Google Sheets, applying business rules, and sending personalized emails through Gmail.

---

## Overview

The workflow performs the following steps:

1. Accept a client registration through an n8n Form.
2. Store or update the client information in Google Sheets.
3. Filter the submitted data.
4. Route the workflow using a Switch node.
5. Send a customized Gmail message based on the user's selection.

---

## Workflow

```
Form Submission
        │
        ▼
Google Sheets
(Append / Update)
        │
        ▼
     Filter
        │
        ▼
     Switch
   ┌─────────┐
   ▼         ▼
Email A   Email B
```

---

## Technologies

- n8n
- Docker Desktop
- Google Sheets API
- Gmail API
- OAuth2
- Google Cloud Console

---

## Features

- Local deployment
- No custom backend required
- Automatic data storage
- Conditional workflow logic
- Automated email notifications
- Google OAuth2 authentication

---

## Screenshots

### Workflow

![Workflow](screenshots/workflow.png)


### You can find the json file of this workflow in the directory (workflow.json)

---

### Registration Form

![Form](screenshots/form.png)

---

### Google Sheet

![Google Sheet](screenshots/google-sheet.png)

---

### Final Email

![Email](screenshots/email.png)

---

## Example Flow

A visitor submits:

- First Name
- Last Name
- Email
- Assets
- Message

↓

The workflow stores the submission in Google Sheets.

↓

A Filter validates the data.

↓

A Switch determines which email template should be used.

↓

The user automatically receives the appropriate email.

---

## Running Locally

### Requirements

- Docker Desktop
- n8n
- Google Cloud Project
- Gmail API enabled
- Google Sheets API enabled

---

### Start n8n

```bash
docker run -it --rm \
-p 5678:5678 \
-v ~/.n8n:/home/node/.n8n \
docker.n8n.io/n8nio/n8n
```

Open:

```
http://localhost:5678
```

---

## Google Configuration

Configure OAuth2 credentials in Google Cloud Console.

Required APIs:

- Gmail API
- Google Sheets API

Redirect URI:

```
http://localhost:5678/rest/oauth2-credential/callback
```

---

## Possible Improvements

- Email templates
- Approval workflow
- CRM integration
- Slack notifications
- Airtable support
- HubSpot integration
- AI-generated responses
- Duplicate detection
- Logging
- Error handling

---


LinkedIn

https://linkedin.com/in/bagheriramin

---

If you find this project useful, consider giving it a ⭐.