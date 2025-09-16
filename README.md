# Intelligent Customer Support Automation
## 🎯 1. Project Objective

To develop an intelligent, fully automated, 24/7 customer support system using a chatbot integrated with backend automation. The system enables users to:

- Create Jira support tickets

- Check the status of existing tickets

- Escalate tickets

All without human intervention, using:

- Dialogflow chatbot

- Python Flask webhook (middleware)

- UiPath RPA bots

- Jira Service Management APIs

## 📝 2. Project Description

This project integrates AI (Dialogflow), RPA (UiPath), and Python Flask API server to automate ticket management in Jira Service Management.

Key Functions:

- Handle customer support queries via chat or voice

- Automatically create or update tickets in Jira

- Respond to users with ticket ID, status, or escalation info

- Work 24/7 without manual effort

Data Flow:

User → Chatbot (Dialogflow) → Python Webhook → UiPath Orchestrator → Jira API
## 🛠️ 3. Tools & Technologies

Dialogflow	- Detect user intent and collect input.

Python Flask	- Web server to handle webhook requests.

Requests Library (Python)	- Call UiPath Orchestrator API.

UiPath Studio	- Automate interaction with Jira API.

UiPath Orchestrator	- Manage and trigger automation.

Jira Service Management	- Ticketing system (via REST API).

Ngrok - Run	Host Flask app for Dialogflow webhook.



