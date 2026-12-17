# 🤖 AI Job Application Assistant

An AI-powered Job Application Assistant built using **n8n, Google Gemini AI, Gmail, and Google Sheets** to simplify and automate the job application process.

## 📌 Project Overview

The AI Job Application Assistant helps applicants analyze job descriptions, match their skills with job requirements, generate professional cover letters, and create application emails using Google Gemini AI.

It also integrates Gmail and Google Sheets to send application emails and track job applications.

## ✨ Key Features

- 📄 AI-powered Job Description Analysis
- 🎯 Resume and Skills Matching
- ✍️ AI-generated Cover Letters
- 📧 Professional Application Email Generation
- 📩 Gmail Integration
- 📊 Google Sheets Job Application Tracking
- 🔀 IF Node Conditional Workflow
- ⚡ Automated Workflow Execution

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| n8n | Workflow Automation |
| Google Gemini AI | AI Content Generation |
| Gmail | Email Integration |
| Google Sheets | Application Tracking |
| JavaScript | Data Processing |
| Prompt Engineering | AI Instructions |

## 🔄 Workflow Architecture

```text
Manual Trigger
      ↓
Applicant & Job Details
      ↓
Build AI Prompt
      ↓
Google Gemini AI
      ↓
Format Application Draft
      ↓
IF Node
      ↓
   True Branch
      ↓
Gmail Integration
      ↓
Google Sheets
```

## ⚙️ Setup Instructions

### Step 1: Import Workflow
Import the provided JSON workflow into your n8n instance.

### Step 2: Configure Gemini AI
- Get a Google Gemini API Key.
- Add the API key to the HTTP Request node.
- Verify the Gemini API configuration.

### Step 3: Configure Gmail
- Connect your Gmail account.
- Configure the email recipient and subject.
- Set the email message using the generated AI output.

### Step 4: Configure Google Sheets
Create a spreadsheet with these columns:

- Applicant Name
- Company Name
- Job Title
- Skills
- Application Date
- Application Status
- Email

Configure the Google Sheets node to append new rows.

### Step 5: Execute Workflow
Click Execute Workflow and check the Gmail and Google Sheets outputs.


## 🎯 Learning Outcomes

Through this project, I learned:

- Building AI-powered automation workflows.
- Integrating Google Gemini with n8n.
- Using IF nodes for conditional logic.
- Connecting Gmail and Google Sheets.
- Creating practical no-code AI solutions.

## 🔮 Future Improvements

- Resume PDF Upload
- ATS Score Analysis
- Job Portal Integration
- Multiple Job Application Tracking
- Automated Follow-up Reminders
- Application Status Notifications

## 👨‍💻 Author

**Aditya Rokade**

AI Automation & No-Code Developer

📍 Sakoli, Maharashtra, India

## ⭐ Support

If you find this project useful, consider giving it a star on GitHub!

---

**Built with ❤️ using n8n + Google Gemini AI**
