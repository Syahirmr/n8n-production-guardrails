# n8n Production Guardrails — Free Starter Edition

> **Catch silent n8n workflow failures before they drop client leads or break downstream automations.**

This public showcase repository contains the **Free Starter (`$0+`)** edition of **n8n Production Guardrails & Gmail-to-Sheets Ops Kit**, tested live end-to-end on **n8n v2.49.9 (Docker)** with Google Sheets.

If you want the complete **Gmail-to-Sheets Idempotent Sync** pipeline (`message_id` deduplication, `SplitInBatches` 1-by-1 processing, `retryOnFail` API backoff, and 1-second rate-limit throttling), get the full **Pro Ops Kit ($19 USD)** on Gumroad:

**[Get the Pro Ops Kit ($19) or Download Packaged Free Starter ($0+) on Gumroad](https://stackwithhere.gumroad.com/l/n8n-production-guardrails)**

---

## What Is Included in This Free Repo

```text
n8n-production-guardrails/
├── README.md                                  # Quickstart & setup guide
├── LICENSE.txt                                # Commercial license terms
├── templates/
│   └── google-sheets-schema.csv               # Ready-to-import Error_Logs & Processed_Leads schemas
└── workflows/
    └── 01-dead-letter-error-logger.json       # Global Error Trigger -> Google Sheets + Telegram/Slack
```

### Free Starter Features (`01-dead-letter-error-logger.json`)
- **Global Dead-Letter Error Logger:** Built on n8n's `Error Trigger` node so one centralized workflow captures failures across every production workflow in your workspace.
- **Fault-Tolerant Payload Normalization:** Safely handles missing fields (including trigger-level failures where `execution.url` is absent) and tags auth, timeout, or rate-limit errors as `HIGH` severity.
- **Dual-Channel Routing (Sheets + Chat Alert):** Appends structured logs to your `Error_Logs` Google Sheet tab and sends instant alerts to **Telegram** and/or **Slack** in parallel so a Google Sheets outage never blocks your chat notification.
- **Zero Hardcoded Credentials:** All tokens and IDs stay inside n8n Credentials and one centralized `Config: Sheet & Alert Channel` node.

---

## Free Starter vs. Pro Ops Kit (`$19` on Gumroad)

| Component / Capability | Free Starter (This Repo / `$0+`) | Pro Ops Kit (`$19 USD` on Gumroad) |
| :--- | :---: | :---: |
| `01-dead-letter-error-logger.json` (Global `Error Trigger` + Sheets + Telegram/Slack) | Included | Included |
| `google-sheets-schema.csv` (`Error_Logs` + `Processed_Leads` headers & sample rows) | Included | Included |
| `02-gmail-to-sheets-idempotent-sync.json` (Idempotent Gmail polling + `message_id` lookup) | — | **Included** |
| Built-in `alwaysOutputData: true` duplicate-skip `If` branch | — | **Included** |
| `SplitInBatches` (`batchSize: 1`) + `retryOnFail` backoff + 1s `Wait` rate-limit throttle | — | **Included** |
| Production Sticky Notes on canvas + end-to-end Gmail-to-Sheets testing notes | — | **Included** |

**[Upgrade to the Pro Ops Kit ($19) on Gumroad](https://stackwithhere.gumroad.com/l/n8n-production-guardrails)**

---

## Requirements

- **n8n:** `v1.60.0+` (self-hosted Docker / `npx n8n`, or n8n Cloud; verified on **v2.49.9**)
- **Google Account:** Google Cloud project (or n8n Cloud OAuth) with **Google Sheets API** enabled
- **Alert Channel (Optional):** Telegram Bot token + Chat ID, or Slack Bot token (`chat:write`) + Channel ID

---

## 5-Minute Quickstart (Free Starter)

1. **Create the `Error_Logs` Tab in Google Sheets**
   - Create a new Google Sheet (for example, `n8n Ops Guardrails`).
   - Create a tab named **`Error_Logs`**.
   - Copy the `Error_Logs` header row from [`templates/google-sheets-schema.csv`](./templates/google-sheets-schema.csv) (`logged_at_utc,severity,workflow_name,workflow_id,failed_node,execution_id,execution_url,execution_mode,error_message,resolution_status`) into row 1.
   - Copy your Spreadsheet ID from the browser URL: `https://docs.google.com/spreadsheets/d/<YOUR_SPREADSHEET_ID>/edit`.

2. **Import `workflows/01-dead-letter-error-logger.json`**
   - In n8n, go to **Workflows -> Add Workflow -> ... (top-right menu) -> Import from File**.
   - Select `workflows/01-dead-letter-error-logger.json`.
   - Open **`Config: Sheet & Alert Channel`** and set:
     - `spreadsheet_id`: your Google Spreadsheet ID
     - `alert_channel`: `"telegram"`, `"slack"`, `"both"`, or `"none"`
     - `telegram_chat_id` or `slack_channel_id` (matching your selected channel)
   - Connect your **Google Sheets OAuth2** credential (and **Telegram** or **Slack** credential if enabled).
   - **Save** the workflow and toggle it **Active**.

3. **Attach It to Any Production Workflow**
   - Open any production workflow you want protected in n8n.
   - Click **Settings (top-right menu -> Settings)**.
   - Under **Error Workflow**, select **`01-dead-letter-error-logger`**.
   - Save the workflow.

4. **Test Safely in n8n**
   > **Important n8n Behavior:** `Error Trigger` **only fires on automatic/production executions** (scheduled, trigger-based, or webhook runs). Clicking manual *Execute workflow* on a failing main workflow does **not** invoke the attached Error Workflow.

   Verify your setup using either method:
   - **Quick Node Preview:** Open `01-dead-letter-error-logger` and click **Execute workflow** directly on the `Error Trigger` node (n8n injects a sample mock error payload) to confirm a row writes to `Error_Logs` and your chat alert fires.
   - **Real End-to-End Trigger Test:** Create a temporary workflow with `Schedule Trigger` (every 1 minute) -> `Stop and Error` (`"Simulated production failure"`), attach `01-dead-letter-error-logger` in **Settings -> Error Workflow**, turn it **Active** for 1 minute, verify the row in `Error_Logs`, and deactivate/delete the temporary test workflow.

---

## License

Licensed under [`LICENSE.txt`](./LICENSE.txt). Free Starter permits personal, educational, internal business, and private client deployments without raw redistribution or competing bundle resale.
