# Setup & Credential Guide: n8n B2B Autonomous Lead Discovery & Verification Workflow

This document details all required API keys, environment variables, and authentication configurations needed to run this n8n automation.

## 🗝️ Required Credentials

| Service / API | Environment Variable / Credential Name | Description |
| :--- | :--- | :--- |
| **APOLLO** | `APOLLO_API_KEY` | Apollo.io API key for prospect search. |
| **HUNTER** | `HUNTER_API_KEY` | Hunter.io key for email verification. |
| **OPENAI** | `OPENAI_API_KEY` | OpenAI key for prospect personalization. |
| **GOOGLE** | `GOOGLE_SHEETS_CREDENTIALS` | OAuth / Service Account for Google Sheets. |
| **SLACK** | `SLACK_BOT_TOKEN` | Slack Token for batch execution reporting. |

---

## ⚙️ Step-by-Step Configuration

1. **Create API Keys**: Obtain credentials for each service listed above.
2. **Add Credentials in n8n**:
   - Go to **Credentials** in n8n.
   - Add new credentials matching the service types.
3. **Testing**:
   - Execute each node individually to verify payload responses.
   - Trigger the workflow via test payload.
