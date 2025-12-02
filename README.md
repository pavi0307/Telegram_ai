# Telegram AI Inventory Assistant – n8n Workflow

This n8n workflow automates Telegram-based inventory queries, delivers AI-powered responses, and supports email notifications. It integrates Telegram, OpenAI, Google Sheets (as inventory), and Gmail, enabling seamless conversational automation.

---

## Overview

Users interact with a Telegram bot to request inventory details. The AI agent applies system instructions to retrieve product information, process queries, generate structured responses, and issue emails as required. Memory, inventory, and email tools together enable responsive, context-aware automation.

---

## System Message in AI Agent

You are a helpful assistant responsible for retrieving inventory data and sending emails using these tools:

- Inventory Sheet Mock Data  
- Email Tool (for report sending)  
- Inventory Database (for product data)  
- Lead Count Form Ideas  
- Email Report Instructions  

**Note:** The assistant selects the email subject line based on context and will not prompt users for subjects.

---

## Architecture

The workflow structure:

1. **Telegram Trigger**  
   Captures incoming messages.
2. **AI Agent**  
   Builds OpenAI prompts using user message, system instructions, memory, and (if needed) inventory data.
3. **Simple Memory**  
   Stores recent user interactions by chat ID.
4. **OpenAI Chat Model**  
   Generates responses using input from AI Agent.
5. **Inventory Data Node**  
   Looks up product info from inventory.xlsx or Google Sheets.
6. **Send Email Node (Gmail)**  
   Sends emails based on AI instructions and logic.
7. **Send Telegram Message**  
   Delivers final responses to users.

---

## Workflow Logic

Process steps:

1. User sends a message to Telegram bot.  
2. Telegram Trigger extracts chat ID, message text, metadata.  
3. AI Agent builds prompt with system message, user message, memory, and inventory (if relevant).  
4. OpenAI Chat returns a response.  
5. Email instructions are run via Gmail if included.  
6. Inventory lookups occur based on user request type.  
7. Telegram message is sent to user.  
8. Conversation memory is updated.

---

## Inventory File

The workflow uses an inventory file named `inventory.xlsx`, containing stock data for lookup by the Inventory Data node.

---

## Node Configuration Summary

| Node                  | Description                                                         |
| :-------------------- | :------------------------------------------------------------------|
| Telegram Trigger       | Triggers on messages, extracts chat info and user details          |
| AI Agent              | Maps system message and user message to OpenAI prompt              |
| Simple Memory         | Maintains user session memory across exchanges                      |
| OpenAI Chat Model     | Uses model (e.g., gpt-4.1-mini) for structured replies             |
| Inventory Data        | Gets inventory row(s) from inventory.xlsx                           |
| Send Email            | Sends HTML emails; subject auto-selected by AI                     |
| Send Telegram Message | Delivers response via Telegram using extracted chat ID             |

---

## Requirements

- Telegram Bot Token  
- OpenAI API Key  
- Google/Gmail OAuth Credentials (if emailing via Gmail)  
- Credentials for Google Sheets or file storage  
- Upload `inventory.xlsx` into the designated location  

---

## How to Use

1. Import workflow JSON into n8n.  
2. Configure credentials.  
3. Upload inventory.xlsx or integrate Google Sheets.  
4. Activate the workflow.  
5. Send messages to the Telegram bot.  
6. AI will analyze requests, reply, fetch inventory, or send emails as needed.

---

## Suitable Use Cases

- Inventory lookups  
- Automated customer support  
- Low-stock email alerts  
- Order and lead assistance  
- Reporting

---

## Notes

- Email subject is always chosen by the AI assistant.  
- Users are never asked for subject lines.  
- Supports both inventory and email actions in single conversations.

---

This workflow leverages n8n automation with AI and Telegram integration, providing a versatile assistant for managing inventories and communications.