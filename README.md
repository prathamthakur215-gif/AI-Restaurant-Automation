# AI-Powered WhatsApp Restaurant Automation

An AI-powered restaurant automation system built using **n8n, Google Gemini, WhatsApp Cloud API, Google Sheets, and Gmail**.

The system allows customers to interact with a restaurant through WhatsApp, place orders, check available food items, ask common questions, and provide payment information. The workflow automatically processes these requests and stores relevant information in Google Sheets.

## Project Overview

Small restaurants often handle customer orders manually through phone calls or WhatsApp messages. This can lead to delayed responses, repetitive work, and difficulty maintaining accurate order records.

This project automates that process using an AI agent connected to WhatsApp.

The system can:

- Communicate with customers through WhatsApp
- Understand natural-language and Hinglish messages
- Maintain short-term conversation context
- Check food availability from Google Sheets
- Answer restaurant FAQs
- Record confirmed orders automatically
- Store payment information
- Send automated WhatsApp responses
- Integrate Gmail for restaurant reporting

## System Architecture

The main workflow follows this structure:

```text
Customer
   |
   v
WhatsApp
   |
   v
WhatsApp Trigger
   |
   v
AI Agent
   |
   +------ Google Gemini
   |
   +------ Conversation Memory
   |
   +------ Inventory (Google Sheets)
   |
   +------ FAQs (Google Sheets)
   |
   +------ Orders (Google Sheets)
   |
   +------ Payments (Google Sheets)
   |
   +------ Gmail
   |
   v
WhatsApp Response
```

## Workflow

![n8n Workflow](screenshots/workflow.png)

The **WhatsApp Trigger** starts the workflow whenever a customer sends a message.

The message is passed to an **AI Agent powered by Google Gemini**. The agent determines what the customer wants and uses the appropriate connected tool.

For example, when a customer places an order:

```text
Customer sends message
        |
        v
AI Agent understands request
        |
        v
Collect customer/order details
        |
        v
Check Inventory
        |
        v
Item Available?
    /          \
   Yes          No
    |            |
Record Order   Inform Customer
    |
    v
Collect Payment Information
    |
    v
Store Payment Details
    |
    v
Send WhatsApp Confirmation
```

## Features

### AI Customer Assistant

Google Gemini is used as the language model behind the restaurant assistant.

The chatbot is configured to communicate naturally in **Hinglish** and handle conversations similar to a restaurant employee.

### Conversation Memory

The workflow maintains short-term conversation context for each WhatsApp user.

This allows the assistant to remember information from previous messages during the conversation instead of asking the same questions repeatedly.

### Inventory Management

Restaurant inventory is maintained using Google Sheets.

Before confirming an order, the AI agent can check the inventory data to determine whether the requested item is available.

### Automated Order Recording

Confirmed orders are automatically stored in the Orders sheet.

Recorded information includes:

- Customer name
- Food item
- Quantity
- Order date
- Order status

Example:

![Orders Sheet](screenshots/orders-sheet.png)

### FAQ Automation

Common restaurant information can be retrieved from a dedicated FAQ sheet.

This allows the assistant to answer questions related to topics such as:

- Restaurant timings
- Delivery information
- Payment methods
- Other common customer queries

### Payment Tracking

The workflow can collect payment information and store it in a dedicated Google Sheet.

The payment records can contain information such as:

- Customer name
- Phone number
- Payment status
- Payment method

### WhatsApp Integration

WhatsApp acts as the customer-facing interface.

Customers do not need to install another application or visit a website. They can interact with the automation directly through WhatsApp.

### Gmail Integration

Gmail is connected to the AI agent to support restaurant reporting and end-of-day workflow automation.

## Technology Stack

| Technology | Purpose |
|---|---|
| n8n | Workflow automation and orchestration |
| Google Gemini | AI language model |
| WhatsApp Cloud API | Customer messaging |
| Google Sheets | Inventory, FAQs, orders and payment data |
| Gmail | Email/reporting integration |
| n8n Memory | Conversation context |

## Demo

A demonstration of the working automation is available here:

**[View Project Demo](demo/restaurant-chatbot-demo.mp4)**

The demo shows the interaction between the customer, WhatsApp chatbot, n8n workflow, and connected services.

## Project Structure

```text
AI-WhatsApp-Restaurant-Automation/
|
|-- README.md
|
|-- workflow/
|   |-- restaurant-automation-sanitized.json
|
|-- screenshots/
|   |-- workflow.png
|   |-- orders-sheet.png
|
|-- demo/
|   |-- restaurant-chatbot-demo.mp4
|
|-- docs/
|   |-- AI_WhatsApp_Restaurant_Automation_Report.pdf
|
|-- .gitignore
```

## Importing the Workflow

The sanitized n8n workflow is available inside the `workflow` directory.

To use it:

1. Install or open n8n.
2. Create a new workflow.
3. Select **Import from File**.
4. Import `restaurant-automation-sanitized.json`.
5. Configure your own credentials for Google Gemini, WhatsApp, Google Sheets, and Gmail.
6. Connect your own Google Sheets documents.
7. Configure your WhatsApp phone number and webhook.
8. Test the workflow before activating it.

## Security

The workflow published in this repository has been sanitized.

API keys, authentication credentials, personal phone numbers, webhook identifiers, email addresses, and other private configuration values are not intentionally included in the public workflow.

Never commit API keys or credentials to a public repository.

## Challenges

Some of the main challenges while building the project were:

- Connecting multiple APIs and services through n8n
- Maintaining conversation context between WhatsApp messages
- Designing prompts that work naturally with Hinglish conversations
- Allowing the AI agent to choose the correct Google Sheets tool
- Keeping order and payment information synchronized
- Building a workflow that behaves like a real restaurant ordering process

## What I Learned

Building this project helped me gain practical experience with:

- AI workflow automation
- n8n
- API integration
- AI agents and tool calling
- Prompt engineering
- Google Sheets automation
- WhatsApp Cloud API
- Conversational memory
- Business-process automation

## Future Improvements

Possible improvements include:

- Automatic inventory reduction after confirmed orders
- Unique order IDs
- Direct order cancellation
- Online payment gateway integration
- Automatic delivery-status updates
- Customer authentication
- Database integration instead of spreadsheets
- Analytics dashboard for restaurant owners
- Improved error handling and fallback mechanisms

## Documentation

Detailed project documentation is available here:

**[View Project Report](docs/AI_WhatsApp_Restaurant_Automation_Report.pdf)**

## Author

**Pratham Thakur**

B.Tech Computer Science Engineering  
Specialization in Artificial Intelligence & Machine Learning

GitHub: [prathamthakur215-gif](https://github.com/prathamthakur215-gif)