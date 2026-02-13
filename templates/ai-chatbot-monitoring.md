# AI Chatbot with Conversation Monitoring using Trilox

Monitor every message your AI chatbot sends and receives — in a real inbox, not execution logs.

**Trilox** logs both sides of every conversation so you can see exactly what your bot is telling customers. No more clicking through n8n executions one by one trying to piece together what happened.

## How It Works

1. A customer sends a message via the chat widget.
2. The visitor message is recorded to **Trilox** using the Record Message node.
3. The AI Agent generates a response using your LLM of choice and conversation memory.
4. The bot response is also recorded to **Trilox**, so both sides of the conversation are visible.
5. The reply is sent back to the customer.
6. Open the **Trilox inbox** to see all conversations — grouped by customer, updated in real time.

## Setup Guide

1. **Install the Trilox community node** in n8n (Settings → Community Nodes → Install `n8n-nodes-trilox`)
2. [Download the template JSON](./ai-chatbot-monitoring.json) and import it into n8n (paste from clipboard)
3. Create a free account at [trilox.io](https://trilox.io)
4. Create a **Project** and an **App** (inbox) in Trilox
5. Generate a **Project API Key** (Project → API Keys → Generate New Key)
6. In n8n, set up **Trilox credentials** using your API key
7. In both "Record message" nodes, **select your App** (inbox) from the dropdown
8. Connect your preferred **LLM** (OpenAI, OpenRouter, Anthropic, etc.)
9. Update the **AI Agent system prompt** to match your business
10. **Activate** the workflow

## Quick Test

1. Open the n8n Chat widget and send a message
2. Check the Trilox inbox — you should see the conversation appear in real time
3. Send a few more messages — both your messages and bot replies should be logged

## Requirements

- [Trilox account](https://trilox.io) (free plan available)
- n8n (cloud or self-hosted)
- Any LLM provider (OpenAI, OpenRouter, Anthropic, etc.)

## How to Customize

- **Different channels:** Replace the n8n Chat trigger with WhatsApp, Telegram, or Messenger triggers — update the Channel field in the Trilox node accordingly
- **Your business context:** Change the AI Agent system prompt to include your FAQ, pricing, product info, and brand personality
- **Smarter agent:** Add tools to the AI Agent (knowledge base lookups, calendar checks, product catalog searches)
- **Omnichannel:** Connect multiple channels to the same Trilox inbox to manage all conversations in one place

## Need Help?

- [Join our Discord](https://discord.gg/g9e6YTqmUs)
- [Visit trilox.io](https://trilox.io)
