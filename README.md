🧬 HIA – Health Insights Agent

An AI-powered system that interprets blood test reports and delivers clear, personalized health analysis.

✨ Overview

HIA is an intelligent health analysis agent built to process medical blood reports and generate meaningful insights using a multi-model AI pipeline. It supports secure uploads, smart report parsing, and session-based tracking for continuous health monitoring.

🔍 Key Capabilities

Advanced AI agent workflow with cascading language models

Learns from previous analyses to improve accuracy over time

Automated blood report interpretation with customized feedback

PDF upload with validation and text extraction (supports files up to 20MB)

User authentication with secure session handling

History dashboard to track past report analyses

Clean, responsive interface with live status updates

🧩 Technologies Used
Frontend

Streamlit

AI Engine

Groq-powered multi-model system:

meta-llama/llama-4-maverick-17b-128e-instruct (primary)

llama-3.3-70b-versatile

llama-3.1-8b-instant

llama3-70b-8192 (backup)

Backend & Services

Supabase (database + authentication)

File Handling

PDFPlumber for report extraction

⚙️ Setup Guide
Prerequisites

Make sure you have:

Python 3.8 or higher

Streamlit (v1.30.0+)

A Supabase project

Groq API credentials

PDFPlumber installed

python-magic-bin (for Windows) OR python-magic (for Linux/macOS)

 Install dependencies:

```bash
pip install -r requirements.txt
```

 Required environment variables (in `.streamlit/secrets.toml`):

```toml
SUPABASE_URL = "your-supabase-url"
SUPABASE_KEY = "your-supabase-key"
GROQ_API_KEY = "your-groq-api-key"
```

