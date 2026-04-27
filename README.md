# 🤖 Telegram AI Personal Assistant (n8n Workflow)

A powerful personal productivity assistant built with **n8n**, **OpenAI**, **Telegram**, **Gmail**, **Google Calendar**, and **Google Sheets**.

This workflow turns Telegram into a smart assistant that can manage daily tasks through natural language messages.

---

## ✨ Features

### 💬 Telegram Chat Assistant

Send messages in Telegram like you’re chatting with a real assistant.

### 📧 Smart Email Sending

Examples:

* Send an email to [client@example.com](mailto:client@example.com) about project delivery
* Mail HR asking for leave tomorrow

### 📅 Calendar Scheduling

Examples:

* Schedule meeting tomorrow at 3 PM
* Remind me to call John next Monday

### 💸 Expense Tracking

Automatically logs expenses into Google Sheets.

Examples:

* Spent ₹450 on food today
* Paid ₹1200 for fuel yesterday

### 🧠 Memory Support

Maintains context for smoother conversations.

### 🌐 Quick Answers

Can answer short factual questions using AI.

---

## 🛠️ Tech Stack

* **n8n** – Workflow automation
* **OpenAI GPT** – AI reasoning & responses
* **Telegram Bot API** – Chat interface
* **Gmail API** – Send emails
* **Google Calendar API** – Schedule events
* **Google Sheets API** – Expense tracker

---

## 📂 Project Structure

```text
telegram-ai-assistant/
├── workflow-template.json
├── README.md
└── .env.example
```

---

## 🚀 Setup Guide

### 1️⃣ Clone Repository

```bash
git clone https://github.com/YOUR_USERNAME/telegram-ai-assistant.git
cd telegram-ai-assistant
```

### 2️⃣ Import Workflow into n8n

* Open n8n
* Import `workflow-template.json`
* Configure credentials

### 3️⃣ Connect Services

Set up these credentials inside n8n:

* Telegram Bot Token
* OpenAI API Key
* Gmail OAuth2
* Google Calendar OAuth2
* Google Sheets OAuth2

### 4️⃣ Activate Workflow

Turn workflow ON and message your Telegram bot.

---

## 💬 Example Commands

```text
Send email to manager@example.com saying I will be late.
Schedule dentist appointment Friday 5 PM.
Spent ₹300 on lunch today.
What is the weather in Kochi?
```

---

## 🔐 Security Note

This repository contains a **template workflow only**.
No secrets, tokens, or personal credentials are included.

Never upload real API keys publicly.

---

## 🌟 Why This Project Matters

This project demonstrates real-world automation skills:

* AI agent workflows
  n- API integrations
* Productivity automation
* Natural language processing
* Multi-service orchestration
* Personal assistant systems

Perfect for portfolios, freelancing, and interviews.

---

## 📈 Future Improvements

* WhatsApp integration
* Voice commands
* Expense analytics dashboard
* Multi-user support
* Travel planning assistant
* Smart reminders

---

## 👨‍💻 Author

**Mahenth M**

Java Developer | Automation Builder | AI Enthusiast

---
