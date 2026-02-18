# Trilox n8n Templates

Ready-made n8n workflow templates for [Trilox](https://trilox.io) — the n8n chatbot inbox with human takeover.

## Video Guide

[![Watch the full tutorial](https://img.youtube.com/vi/O-5dWAGCQ4E/maxresdefault.jpg)](https://youtu.be/O-5dWAGCQ4E)

Full setup tutorial (47 min) — covers installation, setup, and live testing.

## Templates

| Template | Difficulty | Description |
|----------|-----------|-------------|
| [AI Chatbot with Monitoring](templates/ai-chatbot-monitoring.json) | Beginner | Monitor every message your AI chatbot sends and receives — in a real inbox, not execution logs. |
| [Telegram AI Chatbot with Human Takeover](templates/telegram-human-takeover.json) | Intermediate | Complete Telegram chatbot with AI responses, real-time monitoring, and human takeover. No double replies. |

## How to Use

1. Install the **Trilox community node** in n8n (`n8n-nodes-trilox`)
2. Click a template link above → Copy the JSON
3. In n8n: create a new workflow → paste from clipboard
4. Set up your Trilox credentials (API key from [trilox.io](https://trilox.io))
5. Select your App (inbox) in all Trilox nodes
6. Connect your LLM and activate the workflow

## What is Trilox?

Trilox gives n8n developers a proper inbox for chatbot conversations — with human takeover.

- **Monitor** every conversation your bot has, in real time
- **Take over** when the bot fails — the bot goes silent, you reply as human
- **Hand back** to the bot when you're done
- **No double replies** — the Check Handler prevents bot from interfering

Works with WhatsApp, Telegram, Messenger, Instagram, Web Widget, and API.

## Requirements

- [Trilox account](https://trilox.io) (free plan available)
- n8n (cloud or self-hosted)
- Any LLM provider (OpenAI, OpenRouter, Anthropic, etc.)

## Need Help?

- [Join our Discord](https://discord.gg/g9e6YTqmUs)
- [Visit trilox.io](https://trilox.io)
