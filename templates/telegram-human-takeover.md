# Telegram AI Chatbot with Human Takeover using Trilox

Build a Telegram chatbot that your team can take over when the bot can't handle it — without the customer getting double replies.

The AI handles common questions. When it can't help, a human takes over from the **Trilox** inbox. The bot goes silent. The human replies. When done, the bot resumes. All conversations are monitored in real time.

## How It Works

1. Customer sends a message on Telegram (text or voice).
2. The message is recorded to **Trilox** and the handler status is checked.
3. If the bot is in control → the AI Agent responds using structured output with an escalation flag.
4. After the AI responds, the handler is checked **again** — this catches the race condition where a human took over while the AI was still thinking.
5. If the AI decides a human is needed → the conversation is escalated in **Trilox** and the customer is notified.
6. A human takes over from the Trilox inbox → the bot goes completely silent (no double replies).
7. The human replies from Trilox → the reply is forwarded to the customer on Telegram.
8. The human hands back to bot → the bot resumes responding automatically.

## Key Features

- **Double-reply prevention**: Two Check Handler calls — before AND after AI processing — ensure the bot never talks over a human agent.
- **AI-powered escalation**: The bot decides when to escalate based on rules you define in the prompt.
- **Manual takeover**: Humans can take over any conversation anytime from the Trilox inbox.
- **Voice message support**: Telegram voice messages are automatically transcribed and processed like text.
- **Multi-channel ready**: The agent reply router includes placeholders for WhatsApp, Messenger, Instagram, Widget, and API.

## Setup Guide

1. **Install the Trilox community node** in n8n (Settings → Community Nodes → Install `n8n-nodes-trilox`)
2. [Download the template JSON](./telegram-human-takeover.json) and import it into n8n (paste from clipboard)
3. Create a free account at [trilox.io](https://trilox.io)
4. Create a **Project** → **App** (inbox) → **API Key** in Trilox
5. Create a Telegram bot via [@BotFather](https://t.me/botfather) and get the API token
6. In n8n, set up credentials for **Trilox**, **Telegram**, and **OpenAI**
7. In all Trilox nodes, **select your App** (inbox) from the dropdown
8. Update the **AI Agent system prompt** with your business info and escalation rules
9. **Activate** the workflow

## Quick Test

1. Message your Telegram bot: **"Hi, what are your hours?"** → Bot should reply
2. Open the Trilox inbox → you should see the conversation in real time
3. Message: **"I need a refund"** → Bot should escalate to human
4. In Trilox, click **Take Over** on the conversation
5. Reply from Trilox → your message appears on the customer's Telegram
6. Click **Hand Back to Bot** → bot resumes responding

## Requirements

- [Trilox account](https://trilox.io) (free plan available)
- Telegram Bot (via [@BotFather](https://t.me/botfather))
- OpenAI API key (or any LLM provider)
- n8n (cloud or self-hosted)

## How to Customize

- **Escalation rules**: Edit the AI Agent system prompt to define when `is_human_required` should be `true` (refunds, complaints, billing, etc.)
- **Different LLM**: Replace the OpenAI Chat Model with OpenRouter, Anthropic, or any n8n-compatible model node
- **Remove voice support**: Delete the voice branch if you don't need it
- **Add channels**: The Channel Router already has outputs for WhatsApp, Messenger, Instagram, Widget, and API — connect the appropriate send nodes
- **Custom awaiting message**: Edit the "Send Awaiting Message" node to change what customers see while waiting for a human
- **Add knowledge base**: Give the AI Agent tools (Google Docs, Notion, vector store) so it can answer more questions before escalating

## Need Help?

- [Join our Discord](https://discord.gg/g9e6YTqmUs)
- [Visit trilox.io](https://trilox.io)
