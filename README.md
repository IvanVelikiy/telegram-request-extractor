# Telegram AI Request Extractor

An n8n workflow that turns free-text messages into structured records. Send a Telegram bot a message like an email or a lead, and an LLM extracts the name, company, need and urgency, saves them to Airtable and confirms back in the chat. No custom backend: everything runs in n8n.

**Stack:** n8n · Telegram Bot API · Claude API (HTTP Request) · Airtable

## What it does

1. A user sends a message to the Telegram bot.
2. n8n sends the text to the Claude API through an HTTP Request node, with a prompt that asks for JSON only.
3. A Code node parses the reply (tolerating markdown fences and invalid JSON).
4. An If node checks that something useful was extracted.
5. Valid requests are saved to Airtable and confirmed in Telegram. Anything else gets a polite "could not recognise the request" reply and is not saved.

```
Telegram message
      │
      ▼
 Telegram Trigger ──► HTTP Request (Claude API) ──► Code (parse JSON)
                                                         │
                                                         ▼
                                                  If: anything extracted?
                                              true │             │ false
                                                   ▼             ▼
                                         Airtable: create    Telegram: "could not
                                             record          recognise the request"
                                                   ▼
                                         Telegram: confirmation
```

## Extracted fields

| Field | Description |
|---|---|
| `name` | Person's name |
| `company` | Company |
| `need` | What they need |
| `urgency` | `low`, `medium` or `high` |
| `original` | The original message |

## Notes on the design

- **Direct API call:** the Claude API is called from n8n with an HTTP Request node (header authentication, `anthropic-version` header, JSON body), so no extra service is needed.
- **Safe JSON in the body:** the user's text is passed through `JSON.stringify` so quotes and line breaks cannot break the request.
- **Defensive parsing:** the reply is stripped of code fences and parsed inside `try/catch`; bad output becomes empty fields instead of a crash.
- **Validation branch:** junk input is rejected before it reaches the database.

## Airtable table

Table `Requests` with text fields `Name`, `Company`, `Need`, `Urgency` and a long text field `Original`.

## Setup

1. Import [`n8n/telegram-request-extractor.json`](n8n/telegram-request-extractor.json) into n8n.
2. Create credentials: Telegram bot (from @BotFather), Airtable, and a Header Auth credential for the Claude API (`x-api-key`).
3. Select your Airtable base and the `Requests` table in the Airtable node.
4. Activate the workflow and message the bot.

## What I learned

- Calling an LLM API directly from n8n and shaping its output with a system prompt.
- Parsing and validating model output, and handling the cases where it is empty or malformed.
- Branching logic in n8n and user-facing error messages.
