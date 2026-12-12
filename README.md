# WhatsApp AI Order Assistant (n8n + Google Gemini)

An AI sales assistant for online stores. It answers customers on WhatsApp 24/7 in **Roman Urdu, Urdu or English**, shows products from the store's catalog, takes complete **Cash on Delivery** orders, saves them to **Google Sheets** and alerts the store owner on WhatsApp.

Built with **n8n** (AI Agent + tools), **Google Gemini**, **WhatsApp Cloud API** and **Google Sheets**.

![Cover](assets/cover.jpg)

## Demo video

- 🎬 [Demo in Urdu (my voice)](assets/demo-urdu.mp4)
- 🎬 [Demo in English](assets/demo-english.mp4)

All chat replies in the demo are real responses from the n8n workflow. Nothing was scripted.

## The problem

Small online stores in Pakistan sell mostly through WhatsApp, and they lose sales there:

- Customers wait hours for a reply and buy from someone else.
- The owner copies every order by hand, so mistakes happen.
- Messages that arrive at night go unanswered.

## The solution

"Hina" is an AI assistant that runs inside n8n:

| Feature | How it works |
| --- | --- |
| Instant replies, 24/7 | WhatsApp Trigger → AI Agent → WhatsApp reply |
| Talks like the customer | Replies in Roman Urdu, Urdu or English, short WhatsApp-style messages |
| Never invents prices | Reads products, prices, sizes and stock from Google Sheets before answering |
| Complete COD orders | Collects items, size, name, address and city, sends a summary and asks for confirmation |
| Orders saved automatically | Each confirmed order is added to Google Sheets with a unique Order ID (e.g. `SH-261212225543`) |
| Owner alerts | The store owner gets a WhatsApp message for every new order, or when a customer asks for a human |
| Order tracking | Customers can ask "mera order kahan hai?" and get the status |
| Remembers each customer | Conversation memory is kept per WhatsApp number |
| Safe fallbacks | Voice notes and images get a polite "please type your message" reply. If the AI fails, the customer gets an apology message instead of silence |

## Workflow

![n8n workflow](assets/n8n-workflow-test.png)

**Live version** (`workflows/whatsapp-order-assistant-live.json`, 16 nodes):

```
WhatsApp Trigger
  → Is Customer Message?          (ignores delivery/read receipts)
  → Message Type                  (text → AI | voice/image → "please type")
  → Extract Customer Data         (phone, name, message, owner number)
  → Order Assistant (AI Agent)
        ├─ Google Gemini Chat Model
        ├─ Customer Memory        (per phone number)
        ├─ Product Catalog        (Google Sheets: read)
        ├─ Check My Orders        (Google Sheets: read by phone)
        ├─ Create Order           (Google Sheets: append)
        └─ Notify Store Owner     (WhatsApp: send)
  → Send WhatsApp Reply   |  on error → Send Fallback Reply
```

**Test version** (`workflows/whatsapp-order-assistant-test-chat.json`, 10 nodes): the same AI agent and prompt, but you chat with it inside n8n using the Chat Trigger. The catalog, orders and owner alert use demo data in Code tools, so it runs with only a Gemini API key.

## Screenshots

| Product questions | Order summary | Confirmation & tracking |
| --- | --- | --- |
| ![](assets/chat-products.jpg) | ![](assets/chat-order-summary.jpg) | ![](assets/chat-confirm-and-tracking.jpg) |

## Quick start (test version, 5 minutes)

1. Run n8n (self-hosted or cloud).
2. In n8n: **Workflows → Import from File** → `workflows/whatsapp-order-assistant-test-chat.json`.
3. Open **Google Gemini Chat Model** → create a credential with your Gemini API key ([Google AI Studio](https://aistudio.google.com/apikey)) → choose a Flash model.
4. Click **Open chat** and try:
   - `Assalam o Alaikum, men ke liye kya kya hai?`
   - `Black kurta medium size mein 2 chahiye`
   - `Mera naam Ali Raza hai, House 12, Street 5, Model Town, Lahore`
   - `Yes confirm`
   - `Mera pichla order kahan pohancha?`

For the full WhatsApp + Google Sheets setup, see [docs/setup.md](docs/setup.md).

## Tech stack

- **n8n**: workflow automation, AI Agent node, tools, memory
- **Google Gemini**: language model
- **WhatsApp Cloud API** (Meta): receiving and sending messages
- **Google Sheets**: product catalog and order database

## Customising it for your business

The store name, policy (delivery charges, free-delivery limit, exchange policy) and tone are all in the AI Agent's system message, so it can be adapted to any store: clothing, cosmetics, electronics, food delivery, pharmacies and more. The same pattern also works for clinics (appointments), real estate (lead qualification) and restaurants (orders and reservations).

## About me

**Shoukat Aziz**, AI Automation. I build AI chatbots, WhatsApp assistants, AI voice agents, n8n automations and CRM workflows for businesses.

Want an assistant like this for your business? Message me on LinkedIn: [linkedin.com/in/shoukat-aziz](https://www.linkedin.com/in/shoukat-aziz/), or open an issue on this repo.
