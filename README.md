# RS Collection Order Chat WhatsApp Auto-Reply Bot

An AI auto-reply bot for a store's **Business WhatsApp** — answers customers
in Bangla, reads prices from a Google Sheet, takes orders and collects bKash
transaction IDs. Built the way the
[CircuitSage tutorial](https://youtu.be/2ADpAvKkWkE) shows it: **n8n +
Gemini + Google Sheets + Riwhap**.

> ⚠️ The bot **collects** the bKash number and TrxID — it never verifies the
> payment automatically.

## How it works

```
Customer WhatsApp → Webhook → AI Agent (Gemini + memory)
  → Read Products / Read FAQ / Save Order (Google Sheets)
  → Reply via Riwhap
```

## What's inside

| File | What it is |
| --- | --- |
| `nexamart-whatsapp-bot-workflow.json` | Importable n8n workflow (10 nodes) — Webhook → Filter → AI Agent → Sheets tools → Riwhap reply |
| `nexamart-system-prompt.txt` | Bangla system prompt for the AI agent |
| `Products.csv` | 30 products (2 per category) — copy into the Products sheet |
| `FAQ.csv` | FAQ answers — copy into the FAQ sheet |
| `Orders.csv` | Order columns — copy into the Orders sheet |
| `README-nexamart-bot.md` | Full setup guide |

## Setup (what you need)

1. A **Business WhatsApp** number (the number stops working in the normal
   WhatsApp app once connected — use a separate number).
2. A **Riwhap** account, WhatsApp connected via Facebook login.
3. A **Google Sheet** ("Ecommerce Sheet") with Products / FAQ / Orders tabs.
4. A **Gemini API key** (free tier via Google AI Studio).
5. An **n8n** account (Cloud is a 7-day trial) — import the workflow JSON,
   then paste the Sheet ID, Gemini key and Riwhap send URL.

See `README-nexamart-bot.md` for the full step-by-step guide.

## Rules the bot follows

- Prices only from the sheet — never invents a price
- Dhaka delivery ৳80 / outside Dhaka ৳120, Cash on Delivery
- BLACK20 = 20% off first order, 7-day return
- Replies in Bangla (English if the customer writes English)
- No photos or voice messages — politely refuses those
