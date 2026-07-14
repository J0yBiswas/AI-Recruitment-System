# 🤖 AI Recruitment System using n8n & Google Gemini

An end-to-end AI-powered recruitment workflow built with **n8n** and **Google Gemini**.

## 🚀 Workflow Screenshot

![Workflow](docs/workflow.png)

## ✨ Features

- Resume upload from Google Drive
- PDF text extraction
- AI Resume Parsing
- ATS Score Evaluation
- Automatic Interview / Reject Decision
- Gmail Automation
- No Database Required

## 🛠️ Tech Stack

- n8n
- Google Gemini
- Google Drive API
- Gmail API
- JavaScript

## 📌 Workflow

```text
Google Drive Trigger
        ↓
Download File
        ↓
Extract PDF
        ↓
AI Resume Parser
        ↓
JSON Parser
        ↓
ATS Scoring
        ↓
JSON Parser
        ↓
IF Node
     ├── Interview Email
     └── Reject Email
```

## 👨‍💻 Author

**Joy Biswas**