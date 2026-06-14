# Google Sheet → WhatsApp Automation

Zero-code n8n workflow that reads a Google Sheet and sends personalised WhatsApp messages automatically — deployable by non-technical users.

## Tech Stack
n8n · Google Sheets API · WhatsApp Business API · Workflow Automation

## How It Works
1. **Trigger** — checks every 10 minutes
2. **Read Sheet** — loads the Notifications sheet
3. **Filter** — only rows where `Status = "Pending"`
4. **WhatsApp Node** — sends personalised message to each recipient's phone
5. **Update Sheet** — marks row `Sent` to avoid duplicates

## Google Sheet Format
| Name | Phone | Message | Status |
|------|-------|---------|--------|
| Ali  | 923001234567 | Your order is ready! | Pending |

## Setup
1. Import `workflow.json` into n8n
2. Connect Google Sheets credential
3. Add WhatsApp Business API credentials (Meta Developer Portal)
4. Replace `YOUR_GOOGLE_SHEET_ID` and `YOUR_WHATSAPP_PHONE_NUMBER_ID`
5. Activate ✅

---
*BS Artificial Intelligence — BIIT Rawalpindi · 2026*
