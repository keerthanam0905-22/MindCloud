<div align="center">

# 🧠 MindEase
### Student–Teacher Counselling Management System

[![Python](https://img.shields.io/badge/Python-3.9%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Flask](https://img.shields.io/badge/Flask-Backend-000000?style=for-the-badge&logo=flask&logoColor=white)](https://flask.palletsprojects.com/)
[![MySQL](https://img.shields.io/badge/MySQL-Database-4479A1?style=for-the-badge&logo=mysql&logoColor=white)](https://www.mysql.com/)
[![Gemma AI](https://img.shields.io/badge/Gemma_AI-Ollama_Local-8E75B2?style=for-the-badge&logo=google&logoColor=white)](https://ollama.com/)
[![Google Cloud](https://img.shields.io/badge/Google_Cloud-Deployment_Ready-4285F4?style=for-the-badge&logo=googlecloud&logoColor=white)](https://cloud.google.com/)

*A privacy-first, structured, and AI-assisted counselling platform bridging academic performance and student well-being.*

</div>

---

## 📋 Table of Contents
- [🧩 Problem Statement](#-problem-statement)
- [🌱 Project Overview](#-project-overview)
- [🏗️ System Architecture](#️-system-architecture)
- [✨ Key Features](#-key-features)
- [🤖 Responsible AI Usage (Gemma AI)](#-responsible-ai-usage-gemma-ai)
- [📊 Google Technologies Integration](#-google-technologies-integration)
- [🔐 Security & Privacy](#-security--privacy)
- [🧱 Tech Stack](#-tech-stack)
- [📂 Project Structure](#-project-structure)
- [⚙️ Setup & Installation](#️-setup--installation)
- [🧪 Demo Roles](#-demo-roles)
- [🌟 Key Highlights](#-key-highlights)

---

## 🧩 Problem Statement
Educational institutions often lack a secure, structured, and continuous counselling system. Traditional counselling methods rely on informal, unrecorded interactions that are difficult to track and fail to support long-term follow-ups, proactive performance-based intervention, or analytics-driven institutional insights.

---

## 🌱 Project Overview
**MindEase** is a web-based Student–Teacher Counselling Management System designed to provide a confidential, structured, and scalable support ecosystem for educational institutions. 

The platform empowers three core user groups:
* **👩‍🎓 Students:** Seek academic, mental, personal, or health guidance without stigma or hesitation, with optional anonymity.
* **👨‍🏫 Teachers:** Deliver timely, empathetic, and context-aware guidance supported by performance triggers and local AI drafting.
* **🛠️ Administrators:** Monitor institutional counselling trends, manage mentor-mentee assignments, and measure program effectiveness without compromising student privacy.

---

## 🏗️ System Architecture

```text
+-------------------------------------------------------------------+
|                        Client Layer (Web UI)                      |
|      Student Portal   |   Teacher Portal   |   Admin Dashboard    |
|               (HTML5, CSS3, Google Charts, GA4 Tag)               |
+---------------------------------+---------------------------------+
                                  | HTTPS / Session Auth
                                  v
+-------------------------------------------------------------------+
|                   Application Layer (Python / Flask)              |
|  • Role-Based Access Control (RBAC)  • Excel Parser (Pandas)      |
|  • Session & Conversation Manager    • Report Exporter (OpenPyXL) |
+----------------+---------------------------------+----------------+
                 | Parameterized SQL               | Local REST API
                 v                                 v
+---------------------------------+   +-----------------------------+
|      Data Persistence Layer     |   |      Local AI Engine        |
|         MySQL Database          |   |   Gemma AI via Ollama       |
|  (Users, Sessions, Logs, Marks) |   |  (Draft Response Assistant) |
+---------------------------------+   +-----------------------------+
🌟 Key Features
👩‍🎓 Student Module
Account & Privacy Control: Secure authentication, profile management, and optional anonymous counselling requests.

Categorized Requests: Submit counselling requests tailored to Academic, Mental, Personal, or Health needs.

Continuous Conversations: View, track, and continue private, threaded counselling discussions.

Two-Way Outreach: Receive, review, and accept or decline counselling invitations initiated by faculty.

Longitudinal History & Feedback: Maintain a complete record of past sessions and submit post-session ratings and feedback.

👨‍🏫 Teacher Module
Case Management: View assigned student requests and manage active counselling threads.

AI-Assisted Drafting: Generate empathetic, context-aware response drafts using Gemma AI before reviewing and sending.

Academic Performance Triggers: Upload student marks and attendance sheets via Excel (.xlsx/.xls) to automatically flag students needing proactive support.

Proactive Intervention: Initiate direct counselling requests to at-risk students.

Reporting & Exports: Track session histories, view student feedback, and export structured counselling reports to Excel.

🛠️ Admin Module
Role-Based User Management: Manage accounts and permissions across Student, Teacher, and Admin roles.

Mentor-Mentee Mapping: Assign students to designated faculty counsellors.

Privacy-Preserving Oversight: Monitor session statuses and resolution metrics while preserving student anonymity where requested.

Visual Analytics Dashboard: Track real-time counselling trends, category distributions, and anonymous student satisfaction ratings.

🤖 Responsible AI Usage (Gemma AI)
MindEase implements a Human-in-the-Loop (HITL) AI architecture to ensure ethical and safe support:

Assistive Drafting Only: Gemma AI runs locally via Ollama to suggest empathetic, structured reply drafts based on conversation context.

Mandatory Human Review: Teachers retain full editorial control—every AI suggestion must be reviewed, edited, and explicitly approved by a human counsellor before delivery.

Zero Autonomous Decisions: The AI never diagnoses, triages, or communicates directly with students.

Data Sovereignty: Local inference ensures sensitive student conversations never leave the institutional server environment.

📊 Google Technologies Integration
Technology	Role in MindEase	Privacy & Implementation Details
Google Analytics (GA4)	Platform Adoption & Engagement	Tracks active users, session frequency, and feature adoption. Strictly excludes all counselling message text and personal student identifiers.
Google Charts	Admin Visual Analytics	Renders interactive charts on the Admin Dashboard for session statuses (Pending / Responded / Ended), category trends, and activity volume.
Google Cloud	Deployment-Ready Infrastructure	Architected for seamless deployment on Google Cloud App Engine or Compute Engine with Cloud SQL (MySQL) integration.
🔐 Security & Privacy
Role-Based Access Control (RBAC): Strict route protection isolating Student, Teacher, and Admin endpoints.

Confidentiality & Anonymity: Dedicated privacy flags shield student identities in sensitive sessions and admin audits.

SQL Injection Prevention: All database operations utilize parameterized SQL queries.

Telemetry Sanitization: Analytics pipelines and Excel exports strip private message bodies to protect student confidentiality.

🧱 Tech Stack
Layer	Technologies
Frontend	HTML5, CSS3, Google Charts
Backend	Python 3.9+, Flask
Database	MySQL
AI Integration	Gemma AI (Local inference via Ollama)
Analytics	Google Analytics 4 (GA4)
Data & Reporting	Pandas, OpenPyXL (Excel import/export)
Cloud Target	Google Cloud (App Engine / Compute Engine)
📂 Project Structure
Plaintext
MindCloud/
├── app.py                  # Main Flask application, routes, and controllers
├── database.sql            # MySQL schema, tables, and initial setup script
├── requirements.txt        # Python package dependencies
├── static/                 # CSS stylesheets, JS scripts, and static assets
├── templates/              # Jinja2 HTML templates (Student, Teacher, Admin views)
└── README.md               # Project documentation
⚙️ Setup & Installation
Prerequisites
Python 3.9+ installed

MySQL Server installed and running

Ollama installed locally with the Gemma model pulled (ollama pull gemma:2b or gemma2)

1. Clone the Repository
Bash
git clone [https://github.com/keerthanam0905-22/MindCloud.git](https://github.com/keerthanam0905-22/MindCloud.git)
cd MindCloud
2. Create a Virtual Environment & Install Dependencies
Bash
python -m venv venv
# On Windows:
venv\Scripts\activate
# On macOS/Linux:
source venv/bin/activate

pip install -r requirements.txt
3. Configure the MySQL Database
Start your MySQL server and create a new database (e.g., mindease_db).

Import the schema from database.sql:

Bash
mysql -u your_username -p mindease_db < database.sql
Open app.py and update the database connection credentials (host, user, password, database) to match your local environment.

4. Start Local AI Service (Ollama)
Ensure Ollama is running in the background so teachers can generate AI draft suggestions:

Bash
ollama run gemma:2b
5. Run the Application
Bash
python app.py
Navigate to http://127.0.0.1:5000 in your browser to access MindEase.

🧪 Demo Roles
The platform supports three distinct role workflows out of the box (credentials can be pre-seeded via database.sql):

Student: Submit requests, chat with assigned teachers, respond to faculty outreach, and rate completed sessions.

Teacher: Upload academic Excel sheets, trigger proactive interventions, draft replies with Gemma AI, and export reports.

Admin: Assign student-teacher pairs, monitor institution-wide Google Charts metrics, and review anonymized feedback.

🌟 Key Highlights
Privacy-First Design: Built-in anonymity options and sanitized analytics protect vulnerable students.

Proactive Care: Bridges academic data (marks/attendance) with mental and personal well-being.

Ethical AI: Keeps educators in control while reducing administrative drafting overhead.

Institutional Visibility: Turns fragmented conversations into actionable, anonymized campus insights.

MindEase — Combining human empathy, responsible AI, and data analytics for healthier educational communities.

🔗 Repository: github.com/keerthanam0905-22/MindCloud