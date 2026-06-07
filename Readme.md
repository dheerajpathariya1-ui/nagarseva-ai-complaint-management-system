# 🚀 NagarSeva – AI Powered Smart Complaint Management System

> 🏙️ An AI-powered civic complaint management system that automates complaint registration, validation, classification, tracking, notifications, and analytics using n8n workflows and Gemini AI.

---

## 📖 Overview

NagarSeva is an AI-powered civic complaint management system designed to automate the complete complaint lifecycle, from complaint submission to tracking and analytics.

The system validates complaints, detects spam and duplicate submissions, classifies issues using AI, assigns departments and priorities, generates tracking IDs, stores records, sends notifications, and provides real-time complaint analytics.

Built using **n8n Workflow Automation, JavaScript, Gemini AI, Google Sheets, Webhooks, and Gmail Integrations**.

---

# 🎯 Problem Statement

Traditional complaint management systems often suffer from:

- ❌ Fake and spam complaints
- ❌ Duplicate complaint registrations
- ❌ Manual complaint categorization
- ❌ Delayed complaint routing
- ❌ Lack of citizen communication
- ❌ Poor complaint tracking
- ❌ Limited visibility into complaint statistics

✅ NagarSeva solves these challenges using automation, AI, and workflow orchestration.

---

# ✨ Key Features

## 🤖 AI Complaint Classification

## Automatically analyzes complaint content and assigns:

- 📂 Category
- 🔥 Priority Level
- 🏢 Responsible Department

## Supported Categories

- 🛣️ Road
- 💧 Water
- ⚡ Electricity
- 🧹 Sanitation
- 🚌 Transport
- 💻 IT

---

## 🛡️ Fake Complaint Detection

Automatically filters invalid complaints by detecting:

- 🚫 Empty complaints
- 🚫 Meaningless text
- 🚫 Spam submissions
- 🚫 Test complaints
- 🚫 Invalid content

# This helps maintain complaint quality and reduce manual effort.

---

## 🔍 Duplicate Complaint Detection

The system compares incoming complaints against existing records.

### Checks

- 📌 Complaint Issue
- 📍 Complaint Location

### Benefits

- ✅ Prevents duplicate records
- ✅ Reduces redundant work
- ✅ Improves database accuracy

---

## 🏢 Smart Department Routing

Complaints are automatically assigned to the appropriate department.

| Complaint Type        | Department            |
| --------------------- | --------------------- |
| 🛣️ Road Issues        | PWD                   |
| 💧 Water Issues       | Water Department      |
| ⚡ Electricity Issues | Municipal Corporation |
| 💻 IT Issues          | IT Department         |
| 🚌 Transport Issues   | Transport Department  |

---

## 🚦 Automatic Priority Assignment

The system intelligently assigns:

- 🔴 High Priority
- 🟡 Medium Priority
- 🟢 Low Priority

based on complaint severity.

---

## 🆔 Tracking ID Generation

- Every complaint receives a unique tracking ID.

Example:

SC-1749123456789

- Citizens can use this ID to track complaint status.

---

## 📍 Complaint Tracking System

Citizens can:

- 🔎 Enter Tracking ID
- 📄 Retrieve Complaint Details
- 📊 View Current Status
- ⏳ Track Progress

---

## 📧 Automated Email Notifications

- The system automatically sends confirmation emails after successful registration.

Email includes:

- 📄 Complaint Details
- ✅ Registration Status
- 🆔 Tracking Information

---

## 📊 Real-Time Analytics Dashboard

### 🥧 Pie Chart Analytics

Visualizes:

- Complaint Categories
- Complaint Status Distribution
- Department-wise Complaints

### 📈 Column Chart Analytics

Displays:

- Complaint Volume
- Department Performance
- Priority Distribution

---

## 🚨 High Priority Alert System

Automatically highlights:

- 🔴 Pending Complaints
- ⚠️ High Priority Complaints
- 🚨 Critical Cases

---

## 📈 Complaint Resolution Monitoring

Tracks:

- ✅ Resolved Complaints
- ⏳ Pending Complaints
- 🔄 In Progress Complaints

---

# 🏗️ System Architecture

(Keep your architecture diagram here)

---

# ⚙️ Workflow Modules

### 1️⃣ Complaint Registration

- Receive complaint data
- AI classification
- Department assignment
- Priority assignment
- Tracking ID generation
- Complaint storage

### 2️⃣ Fake Complaint Detection

- Spam detection
- Empty complaint detection
- Invalid text detection
- Complaint validation

### 3️⃣ Duplicate Complaint Detection

- Existing complaint comparison
- Duplicate prevention
- Data consistency management

### 4️⃣ Analytics Dashboard Automation

- Auto-update charts
- Generate analytics
- Monitor complaint statistics
- Highlight important complaints

### 5️⃣ Complaint Tracking System

- Tracking ID verification
- Complaint retrieval
- Status tracking
- Citizen updates

---

# 🛠️ Tech Stack

| Technology    | Purpose                  |
| ------------- | ------------------------ |
| n8n           | Workflow Automation      |
| JavaScript    | Business Logic           |
| Gemini AI     | Complaint Classification |
| Google Sheets | Complaint Database       |
| Gmail API     | Email Notifications      |
| Webhooks      | API Communication        |
| Google Charts | Analytics Dashboard      |

---

# 📂 Project Structure

(Keep your existing project structure section)

---

# 📚 Learning Outcomes

Through this project I gained practical experience in:

- Workflow Automation
- AI Integration
- Webhooks
- API Development
- Data Validation
- Duplicate Detection Logic
- Analytics Automation
- System Design
- Event Driven Architecture
- Business Process Automation

---

# 👨‍💻 Author

** Dheeraj Pathariya **

Aspiring Full Stack Developer passionate about workflow automation, AI-powered systems, and scalable software development.
