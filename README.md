# AI Business Email Assistant (n8n + Gmail + Telegram)

An n8n workflow that sorts incoming Gmail, drafts replies with AI, and lets you review and send them from a Telegram chat. No reply is sent until you tap **Send**.

## Features

- Classifies each email: Customer Support, Sales Lead, Billing, Work, Personal, Verification Code (OTP, sign-in and password reset links), Spam or Other
- Sets a priority (high, medium, low) and adds Gmail labels
- Drafts a professional reply and sends it to Telegram
- Buttons: Send, Skip, Shorter, More professional, Apologize
- Edit a draft by sending a message such as `2:30 PM` or `remove the last sentence`
- Telegram alert for high priority emails that have no drafted reply
- Reminder every 2 hours for unanswered high priority drafts, until you send, skip or reply in the same Gmail thread

## Workflow overview

![The workflow in n8n](images/workflow.png)

## Walkthrough

### 1. A new email arrives
A client writes: *"What time on Sunday?"* The workflow checks Gmail every minute, classifies the email and adds an `AI/...` label.

### 2. You get a draft on Telegram
The message shows the priority, category, sender, a short summary and a suggested reply.

![Draft on Telegram with Send and Skip buttons](images/telegram-draft.png)

*Screenshot from an earlier version. The current one also has Shorter, More professional and Apologize buttons.*

### 3. You adjust it
Tap a quick button, or send a message in plain words:

| You send | Result |
|---|---|
| `2:30 PM` | The time is added to the reply |
| `remove the last sentence` | The sentence is removed |
| `say Monday instead of Sunday` | The day is changed |

Each change comes back as a new draft.

### 4. You send or skip
**Send** replies in the same Gmail thread and confirms with *Sent*. **Skip** closes the draft.

### 5. You forget? It reminds you
An unanswered high priority draft triggers a reminder every 2 hours.

## Architecture

```mermaid
flowchart LR
    A[New Gmail] --> B[AI classify and draft]
    B --> C[Gmail labels]
    B --> D[Telegram draft]
    D -->|Send| E[Gmail reply]
    D -->|Edit| F[AI rewrite] --> D
    D -->|Skip| G[Closed]
```

## Requirements

- n8n (Cloud, or self-hosted with a public HTTPS address)
- A Gmail account connected with OAuth2
- A Telegram bot created with @BotFather, and your chat ID
- A Google Gemini credential

## Setup

1. Import `workflow.json` into n8n.
2. Select your Gmail, Telegram and Gemini credentials in the nodes.
3. Create a data table named `email_drafts`:

   | Column | Type |
   |---|---|
   | tgMessageId | number |
   | emailId | string |
   | subject | string |
   | reply | string |
   | status | string |
   | priority | string |
   | reminded | boolean |
   | lastReminded | date |

4. Select that table in every Data Table node.
5. Replace `YOUR_CHAT_ID` in the Telegram nodes and in the `Read Update` code node. `YOUR_DATA_TABLE_ID` marks the Data Table nodes from step 4.
6. Replace `YOUR_NAME` in the instructions of `Analyze Email` and `Rewrite Reply`.
7. Run the **Run Once To Create Labels** trigger once.
8. Publish the workflow.

## Limitations

- Built for a single user and a single Telegram chat
- Reminders run day and night
- A reply sent as a new email, outside the original thread, is not detected
- Email text is sent to the AI provider, so check your privacy requirements before using it with customer data

## Project structure

```
workflow.json               n8n workflow (credentials and IDs removed)
images/                     workflow and Telegram screenshots
README.md
```
