# NANO — AI-Powered Email Assistant

A lightweight, 15-node **n8n** workflow powered by **Google Gemini** that scans your Gmail inbox every morning at 8:00 AM, summarizes incoming messages, filters out noise, drafts polite HTML replies, and asks for your **one-tap approval on Telegram** before sending.

![NANO AI Email Assistant Workflow](assets/workflow-overview.png)

---

## Key Features

* **Scheduled Daily Inbox Scan:** Automatically checks incoming Gmail messages every morning at 8:00 AM (plus manual trigger for instant testing).
* **AI Triage & Summarization:** Uses an n8n **AI Agent** connected to **Google Gemini** to generate a concise summary and decide whether a message actually requires a reply (ignoring spam, newsletters, and automated promos).
* **Structured Output Parsing:** A custom **JavaScript** node parses the AI agent's JSON output cleanly into `summary`, `needs_reply`, and `html_reply` fields.
* **Human-in-the-Loop Telegram Approval:**
  * **Reply Needed (`true`):** Saves the AI-generated HTML reply as a **Gmail Draft**, sends a formatted summary + draft preview to **Telegram** with **Approve / Disapprove** buttons (`sendAndWait`), and waits for confirmation.
  * **No Reply Needed (`false`):** Sends a quiet summary notification to **Telegram** letting you know no action is required.
* **Zero-Clutter Execution:** Upon Telegram approval, the workflow fetches the draft, extracts the sender's email address, sends the reply through Gmail, and deletes the temporary draft automatically.

---

## Tech Stack

* **Orchestration:** n8n (Schedule Trigger, Manual Trigger, AI Agent, IF, JavaScript Code Node, NoOp)
* **AI / LLM:** Google Gemini Chat Model
* **Integrations:** Gmail API (read, create/get/delete drafts, send), Telegram Bot API (alerts & interactive approval)

---

## Workflow Architecture

```text
[Schedule Trigger (8 AM) / Manual Trigger]
                   │
                   ▼
          [Fetch Gmail Message]
                   │
                   ▼
   [AI Agent (Google Gemini Chat Model)]
                   │
                   ▼
     [JavaScript: Parse JSON Output]
                   │
                   ▼
           [If Reply Needed?]
            ├── (No)  ──► [Telegram: Summary Only Notification]
            └── (Yes) ──► [Create Gmail Draft]
                                  │
                                  ▼
                 [Telegram: Send Summary & Request Approval]
                                  │
                                  ▼
                           [If Approved?]
                            ├── (No)  ──► [Do Nothing]
                            └── (Yes) ──► [Get Draft] ─► [Send Email] ─► [Delete Draft]
