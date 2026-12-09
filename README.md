# WhatsApp AI Agent with n8n

An AI chatbot on WhatsApp, built with **n8n**. A user sends a message on WhatsApp, the AI agent understands it, can read data from Google Sheets, and replies automatically on WhatsApp.

## Demo
<img width="461" height="560" alt="workflow" src="https://github.com/user-attachments/assets/c75e64fe-faff-458c-add3-929430f5534b" />

<img width="1305" height="595" alt="linke" src="https://github.com/user-attachments/assets/7149e3fd-666e-41c3-81da-958c6616f60e" />

<img width="1286" height="643" alt="n8n" src="https://github.com/user-attachments/assets/e4c9e8eb-298e-4c38-92c1-676dac205e45" />








## How it works

```
WhatsApp message
      ↓
WhatsApp Trigger (n8n)
      ↓
AI Agent  ←── OpenRouter Chat Model (free LLM)
   │      ←── Simple Memory (remembers each user's chat)
   │      ←── Google Sheets Tool (reads rows from a sheet)
      ↓
WhatsApp Send Message (reply to the user)
```

## Tech stack

| Part | Tool |
|---|---|
| Automation | n8n (self-hosted with Docker) |
| AI model | OpenRouter (free models) |
| Memory | n8n Simple Memory (per WhatsApp user) |
| Data | Google Sheets |
| Messaging | WhatsApp Business Cloud API (Meta) |

## Features

- Replies to WhatsApp messages automatically with AI
- Remembers the conversation for each user (session = WhatsApp number)
- Can look up information from a Google Sheet
- Uses free AI models, so it costs nothing to test

## Setup

1. Run n8n with Docker.
2. Import `workflow.json` in n8n (**Workflows → Import from File**).
3. Add your own credentials:
   - **OpenRouter API** key (free key from openrouter.ai)
   - **WhatsApp OAuth** (for the trigger) and **WhatsApp API** access token (for sending)
   - **Google Sheets OAuth2**
4. Select your Google Sheet in the Google Sheets tool node.
5. WhatsApp needs a public HTTPS URL for the webhook. When running locally, use a tunnel (ngrok or Cloudflare Tunnel) and set `WEBHOOK_URL` in n8n.
6. Publish the workflow and send a message to your WhatsApp number.

## What I learned

- Building an AI agent with tools and memory in n8n
- Connecting the WhatsApp Business Cloud API (test numbers, allowed recipients, permanent tokens)
- Setting up Google OAuth (consent screen, test users, redirect URIs)
- Fixing common errors: invalid_client, org_internal, insufficient credits, recipient not in allowed list

## Next steps

- Deploy on a VPS so the bot runs 24/7
- Add more tools (booking, order status)
- Add support for voice notes and images


