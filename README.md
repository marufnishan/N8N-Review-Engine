# Review Engine — Setup Guide
## Full GHL-Style System on n8n

---

## 📁 Files Included

| File | Purpose |
|------|---------|
| `review-engine-workflow.json` | Main workflow: trigger → delay → SMS/Email → funnel → logging |
| `review-monitor-workflow.json` | Monitoring: polls Google hourly → AI replies |
| `rating-landing-page.html` | The funnel gate page customers visit to rate you |

---

## 🔑 Credentials to Set Up in n8n

### 1. Twilio (SMS)
- Go to [twilio.com](https://twilio.com) → get Account SID + Auth Token
- In n8n: Settings → Credentials → Add → Twilio API
- Replace `+1YOUR_TWILIO_NUMBER` in both workflows

### 2. Email (SMTP / SendGrid)
- SendGrid: [sendgrid.com](https://sendgrid.com) → API Key
- Or use Gmail/Outlook SMTP
- In n8n: Settings → Credentials → Add → SMTP

### 3. Slack (notifications)
- Create a Slack App at [api.slack.com](https://api.slack.com)
- Add Bot Token Scopes: `chat:write`
- In n8n: Settings → Credentials → Add → Slack API
- Create channels: `#reviews` and `#complaints-urgent`

### 4. Google Sheets (logging)
- In n8n: Settings → Credentials → Add → Google Sheets OAuth2
- Create a sheet with columns: Timestamp, Customer Name, Email, Phone, Rating, Type, Priority, Complaint ID
- Replace `YOUR_GOOGLE_SHEET_ID` with your sheet ID (from the URL)

### 5. Google Business Profile API (monitoring workflow only)
- Go to [Google Cloud Console](https://console.cloud.google.com)
- Enable "My Business API" and "Business Profile Performance API"
- Create OAuth2 credentials
- Replace `YOUR_ACCOUNT_ID` and `YOUR_LOCATION_ID`
- Find your Place ID at: https://developers.google.com/maps/documentation/javascript/place-id

### 6. Anthropic Claude API (AI replies — monitoring workflow only)
- Get API key at [console.anthropic.com](https://console.anthropic.com)
- In n8n: Settings → Credentials → Add → Anthropic API

---

## 🚀 Setup Steps

### Step 1: Import Workflows
1. Open n8n
2. Click **+ New** → **Import from file**
3. Import `review-engine-workflow.json`
4. Import `review-monitor-workflow.json`

### Step 2: Set Your Placeholders
Search & replace ALL of these in both workflows:

| Placeholder | Replace with |
|------------|-------------|
| `YOUR-DOMAIN.com` | Your actual domain |
| `YOUR_TWILIO_NUMBER` | Your Twilio phone number |
| `YOUR_GOOGLE_PLACE_ID` | Your Google Place ID |
| `YOUR_PAGE_ID` | Your Facebook Page ID |
| `YOUR_GOOGLE_SHEET_ID` | Your Google Sheet ID |
| `YOUR_ACCOUNT_ID` | Google Business Account ID |
| `YOUR_LOCATION_ID` | Google Business Location ID |

### Step 3: Host the Landing Page
1. Open `rating-landing-page.html`
2. Update the 3 config variables at the bottom of the script:
   - `N8N_WEBHOOK` → your n8n webhook URL
   - `GOOGLE_REVIEW_URL` → your Google review link
   - `FACEBOOK_REVIEW_URL` → your Facebook review link
3. Host on Vercel, Netlify, or any static host (free tier works)

### Step 4: Configure the Webhook URLs
1. In n8n, activate the **Webhook Trigger (CRM/POS)** node — copy its URL
2. This is what your CRM/POS calls when a job is complete
3. Activate **Receive Customer Rating** webhook — this is called by the landing page

### Step 5: Test the Full Flow
Send a test payload to your trigger webhook:
```json
{
  "customer_name": "Test Customer",
  "phone": "+1234567890",
  "email": "test@email.com",
  "business_name": "Your Business",
  "job_type": "Test Service"
}
```

---

## 🔄 How It Works

```
Job Complete (CRM POST)
        ↓
  Wait 2 hours
        ↓
  Generate unique review link
        ↓
  SMS + Email sent to customer
        ↓
  Customer clicks link → Landing Page
        ↓
  Customer rates 1–5
        ↓
  ┌─────────────────────────────────┐
  │  Rating ≥ 4  │   Rating 1–3    │
  │  (Happy)     │   (Unhappy)     │
  ├─────────────────────────────────┤
  │ → Google &   │ → Private form  │
  │   Facebook   │ → Slack urgent  │
  │   links sent │ → You follow up │
  │ → Slack      │                 │
  │   celebration│                 │
  └─────────────────────────────────┘
        ↓
  Log to Google Sheets
```

---

## ⚙️ Customisation

**Change the delay**: Edit the "Wait" node (currently 2 hours). Common: 1hr for restaurants, 24hrs for services, 3 days for products.

**Add follow-up SMS**: Duplicate the wait + SMS nodes, set to 24hrs later, only if no rating received.

**Multi-location**: Add a `location_id` field to the trigger payload and use it to route to different Google Place IDs.

**Facebook reviews via API**: Facebook's review API requires Business Manager access. Alternatively, just link to `https://www.facebook.com/YOUR_PAGE/reviews` — no API needed.

---

## 🛟 Support
- n8n docs: https://docs.n8n.io
- Twilio SMS: https://www.twilio.com/docs/sms
- Google Business API: https://developers.google.com/my-business
