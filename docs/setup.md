# Setup guide: live WhatsApp version

This guide connects `workflows/whatsapp-order-assistant-live.json` to a real WhatsApp number and a Google Sheet.

## What you need

- n8n reachable on a **public HTTPS URL** (a VPS with a domain, or a tunnel such as ngrok for testing). WhatsApp cannot send messages to `localhost`.
- A Meta (Facebook) developer account.
- A Google account.
- A Gemini API key from [Google AI Studio](https://aistudio.google.com/apikey).

## 1. Import the workflow

In n8n: **Workflows → Import from File** → `workflows/whatsapp-order-assistant-live.json`.

## 2. Google Sheet

1. Create a new Google Sheet with two tabs:
   - **Products**: use `sample-data/products.csv` (File → Import → Upload → "Insert new sheet", then rename the tab to `Products`).
   - **Orders**: use `sample-data/orders-template.csv` (headers only), tab name `Orders`.
2. In n8n, open **Product Catalog** → create a **Google Sheets OAuth2** credential → sign in → choose your sheet.
3. Choose the same credential and sheet in **Check My Orders** and **Create Order**.

On self-hosted n8n, Google OAuth needs your own OAuth client:
Google Cloud Console → new project → enable **Google Sheets API** and **Google Drive API** → OAuth consent screen (External, add yourself as a test user) → create an OAuth client of type **Web application** with this redirect URI:

```
https://YOUR-N8N-DOMAIN/rest/oauth2-credential/callback
```

Paste the Client ID and Client Secret into the n8n credential.

## 3. WhatsApp Cloud API

1. Go to [developers.facebook.com](https://developers.facebook.com) → **My Apps → Create App** → type **Business** → add the **WhatsApp** product.
2. Meta gives you a free **test phone number**. Add up to 5 recipient numbers you will test with.
3. Copy the **Phone Number ID**, **WhatsApp Business Account ID** and an **Access Token** (for production, create a permanent System User token).
4. In n8n create two credentials:
   - **WhatsApp OAuth API** (App ID + App Secret) → use it in **WhatsApp Trigger**.
   - **WhatsApp API** (Access Token + Business Account ID) → use it in **Send WhatsApp Reply**, **Send Fallback Reply**, **Ask For Text Message** and **Notify Store Owner**.
5. Publish (activate) the workflow. The WhatsApp Trigger registers its webhook with Meta.

## 4. Gemini

Open **Google Gemini Chat Model** → create a credential with your Gemini API key → choose an available Flash model. If Google retires a model, simply pick a newer one from the dropdown.

## 5. Owner number

In **Extract Customer Data**, replace `923001234567` in **ownerWhatsApp** with the store owner's WhatsApp number (country code, no `+`). With Meta's test number, this number must also be in your allowed recipients list.

## 6. Test

Send "Assalam o Alaikum" from an allowed number to the WhatsApp test number. Check **Executions** in n8n if anything fails.

## Security notes

- Never commit API keys, tokens or `.env` files. The exported workflows in this repo contain no credentials.
- Use a permanent System User token for production, and rotate it if it is ever exposed.
