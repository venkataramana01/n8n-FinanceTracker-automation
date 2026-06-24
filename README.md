<h1 align="center">🤖 AI Personal Finance Tracker</h1>
<p align="center">
  <img src="https://img.shields.io/badge/n8n-Automation-orange?style=for-the-badge&logo=n8n"/>
  <img src="https://img.shields.io/badge/Telegram-Bot-blue?style=for-the-badge&logo=telegram"/>
  <img src="https://img.shields.io/badge/Groq-AI-red?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/Google_Sheets-Database-green?style=for-the-badge&logo=googlesheets"/>
</p>



<p align="center">
Track expenses effortlessly through Telegram using AI-powered transaction analysis and automated Google Sheets logging.
</p>

---

## 📌 Project Overview

The AI Personal Finance Tracker is an intelligent expense management system built with **n8n automation**.

Users can simply send expense messages through Telegram, and the AI Agent automatically analyzes the transaction, categorizes it, stores it in Google Sheets, and sends confirmation back to the user.

This eliminates manual expense tracking while providing a simple conversational interface.

---

## 🚀 Features

* 📱 Telegram-Based Expense Tracking
* 🤖 AI-Powered Expense Analysis
* 🧠 Context Memory Support
* 📊 Automatic Google Sheets Logging
* ✅ Smart Validation & Categorization
* 💬 Instant User Feedback
* ⚡ Real-Time Processing

---
## 🏗️ Workflow Architecture
 <img width="1704" height="592" alt="workflow" src="https://github.com/user-attachments/assets/f5c2f4b7-2c59-4145-9343-d49e45ad1e84" />

## 🏗️ Workflow Process

```text
Telegram User
      │
      ▼
Telegram Trigger
      │
      ▼
AI Agent (Groq Model)
      │
      ▼
Expense Validation
      │
 ┌────┴────┐
 │         │
Valid    Invalid
 │         │
 ▼         ▼
Google    Casual
Sheets    Response
 │
 ▼
Success Message
```

---
---

## 🔄 How It Works

### Step 1

User sends a message through Telegram.

Example:

```text
Spent ₹250 on lunch
```

### Step 2

The Telegram Trigger captures the message.

### Step 3

The Groq AI Agent extracts:

* Amount
* Expense Category
* Description
* Date

### Step 4

The IF node validates the extracted information.

### Step 5

If valid:

* Expense is added to Google Sheets
* User receives confirmation message

### Step 6

If invalid:

* User receives Casual Response for message

---

## 🛠️ Tech Stack

| Technology       | Purpose             |
| ---------------- | ------------------- |
| n8n              | Workflow Automation |
| Telegram Bot API | User Interface      |
| Groq LLM         | AI Processing       |
| Google Sheets    | Expense Database    |
| Simple Memory    | Context Retention   |

---

## 📂 Repository Structure

```text
.
├── README.md
├── workflow.json
├── workflow.png
```

---

## 🎥 Demo Video

Watch the complete project demo:

👉 https://drive.google.com/file/d/1rRgn-qDrf05WcFYBX5qZG15_FgcuDAIN/view?usp=sharing

---

## 🚀 Setup Instructions

### Clone Repository

```bash
git clone https://github.com/venkataramana01/n8n-FinanceTracker-automation.git
```

### Import Workflow

1. Open n8n
2. Click **Import Workflow**
3. Upload `workflow.json`

### Configure Credentials

Add:

* Telegram Bot Token
* Groq API Key
* Google Sheets Credentials

### Execute Workflow

Activate workflow and start sending expense messages through Telegram.

---

## 📊 Example Transactions

```text
Spent ₹150 on breakfast
```

```text
Paid ₹500 for electricity bill
```

```text
Bought groceries for ₹1200
```

```text
Movie tickets ₹400
```

---
---

## 🎯 Future Improvements

* Monthly Expense Reports
* Budget Tracking
* Spending Analytics Dashboard
* Category-Based Insights
* Voice Expense Entry
* Multi-User Support
* Database Integration (MongoDB/PostgreSQL)

---

## 📄 License

Licensed under the MIT License.

---

## 👨‍💻 Author

**Venkata Ramana Achuta**

Computer Science Engineering Student

* Java Developer
* AI Automation Enthusiast
* n8n Workflow Builder

GitHub: https://github.com/venkataramana01

LinkedIn: https://www.linkedin.com/in/venkata-ramana-achuta-8374a62a1/

---

<p align="center">
⭐ If you found this project useful, please give it a star.
</p>
