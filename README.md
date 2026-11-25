# 🧠 MindEase

## Student–Teacher Counselling Management System

<div align="center">

![Python](https://img.shields.io/badge/Python-3.9%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-Backend-000000?style=for-the-badge&logo=flask&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-Database-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![Gemma AI](https://img.shields.io/badge/Gemma_AI-Ollama_Local-8E75B2?style=for-the-badge&logo=google&logoColor=white)
![Google Cloud](https://img.shields.io/badge/Google_Cloud-Deployment_Target-4285F4?style=for-the-badge&logo=googlecloud&logoColor=white)

**A privacy-conscious, structured, and AI-assisted counselling platform connecting academic performance with student well-being.**

</div>

---

## 📋 Table of Contents

- [🧩 Problem Statement](#-problem-statement)
- [🌱 Project Overview](#-project-overview)
- [🏗️ System Architecture](#️-system-architecture)
- [✨ Key Features](#-key-features)
- [🤖 Responsible AI Usage](#-responsible-ai-usage-gemma-ai)
- [📊 Google Technologies Integration](#-google-technologies-integration)
- [🔐 Security and Privacy](#-security-and-privacy)
- [🧱 Tech Stack](#-tech-stack)
- [📂 Project Structure](#-project-structure)
- [⚙️ Setup and Installation](#️-setup-and-installation)
- [🧪 Demo Roles](#-demo-roles)
- [🌟 Key Highlights](#-key-highlights)
- [🏁 Conclusion](#-conclusion)

---

## 🧩 Problem Statement

Educational institutions often lack a secure, structured, and continuous counselling management system.

Traditional counselling methods frequently rely on informal interactions that are difficult to document, monitor, and follow up on. They may also lack mechanisms for identifying students who need support based on academic performance and for generating institutional insights.

There is a need for a centralized platform that connects student support, teacher guidance, academic monitoring, and responsible technology.

---

## 🌱 Project Overview

**MindEase** is a web-based Student–Teacher Counselling Management System designed to provide a structured platform for counselling and student support in educational institutions.

The platform connects three major user groups:

- **👩‍🎓 Students:** Submit counselling requests, communicate with teachers, and maintain counselling history.
- **👨‍🏫 Teachers:** Provide guidance, monitor academic performance, and use AI-assisted response suggestions.
- **🛠️ Administrators:** Manage users, assign students to teachers, and monitor counselling activities through analytics.

MindEase focuses on:

- Confidential counselling interactions
- Continuous follow-up conversations
- Academic performance-based intervention
- Responsible AI assistance
- Data-driven institutional insights

---

## 🏗️ System Architecture

MindEase follows a layered architecture in which the frontend communicates with the Flask backend, which manages database operations, counselling workflows, reporting, and AI-assisted suggestions.

```text
+-------------------------------------------------------------------+
|                        PRESENTATION LAYER                         |
|                                                                   |
|       Student Portal       Teacher Portal      Admin Dashboard    |
|                                                                   |
|                    HTML, CSS, JavaScript                          |
+--------------------------------+----------------------------------+
                                 |
                                 | HTTP Requests / Sessions
                                 v
+-------------------------------------------------------------------+
|                     APPLICATION LAYER                             |
|                                                                   |
|                       Python / Flask                              |
|                                                                   |
|  +------------------+  +------------------+  +-----------------+  |
|  | Authentication  |  | Counselling      |  | Academic        |  |
|  | and RBAC         |  | Management       |  | Performance     |  |
|  +------------------+  +------------------+  +-----------------+  |
|                                                                   |
|  +------------------+  +------------------+  +-----------------+  |
|  | Session and      |  | Excel Processing |  | Report          |  |
|  | Conversation     |  |                  |  | Generation      |  |
|  +------------------+  +------------------+  +-----------------+  |
+----------------------+----------------------+--------------------+
                       |                      |
                       | SQL Queries          | Local AI API
                       v                      v
+--------------------------------+  +-------------------------------+
|       DATA LAYER                |  |         AI LAYER              |
|                                |  |                               |
|       MySQL Database           |  |       Gemma AI                 |
|                                |  |       Through Ollama          |
|  Users                         |  |                               |
|  Counselling Requests          |  |  AI-Assisted Draft Responses  |
|  Counselling Conversations     |  |                               |
|  Academic Performance          |  |  Teacher Review and Approval  |
|  Feedback and Reports          |  |                               |
+--------------------------------+  +-------------------------------+
```

### Architecture Workflow

1. Users interact with the application through their respective dashboards.
2. The Flask backend authenticates users and handles role-specific operations.
3. Counselling information and academic records are managed through the MySQL database.
4. Teachers can use Gemma AI to generate draft responses for counselling conversations.
5. Academic records uploaded through Excel can support performance-based counselling identification.
6. Administrators can view counselling activity through dashboard visualizations.

---

## ✨ Key Features

### 👩‍🎓 Student Module

- **Secure Authentication:** Student login and profile management.
- **Categorized Counselling Requests:** Submit requests under Academic, Mental, Personal, or Health categories.
- **Continuous Conversations:** View and continue counselling discussions with assigned teachers.
- **Teacher-Initiated Requests:** Receive counselling invitations from teachers and accept or reject them.
- **Counselling History:** Maintain records of previous counselling interactions.
- **Feedback System:** Submit ratings and feedback after counselling sessions.
- **Privacy Options:** Support for anonymous counselling requests where implemented.

### 👨‍🏫 Teacher Module

- **Counselling Management:** View assigned student requests and manage conversations.
- **AI-Assisted Drafting:** Generate suggested responses using Gemma AI.
- **Academic Performance Monitoring:** Upload student marks and attendance through Excel files.
- **Performance-Based Intervention:** Identify students who may benefit from additional academic support.
- **Proactive Counselling:** Initiate counselling requests to students.
- **Counselling History:** Track previous interactions and student feedback.
- **Excel Reporting:** Export counselling reports for institutional use.

### 🛠️ Admin Module

- **Role-Based User Management:** Manage Student, Teacher, and Admin accounts.
- **Teacher Assignment:** Assign students to designated teachers.
- **Counselling Monitoring:** Monitor counselling request statuses and activity.
- **Analytics Dashboard:** View counselling trends and category-wise statistics.
- **Feedback Monitoring:** Review student feedback and ratings, with anonymity considered where supported.

---

## 🤖 Responsible AI Usage (Gemma AI)

MindEase integrates **Gemma AI through Ollama** to assist teachers in preparing counselling responses.

The system follows a Human-in-the-Loop approach.

### How AI Assistance Works

1. A teacher opens an existing counselling conversation.
2. The application provides relevant conversation context to the AI component.
3. Gemma AI generates a suggested response.
4. The teacher reviews and edits the suggestion.
5. The teacher decides whether to send the final response.

### Responsible AI Principles

- **Assistive, Not Autonomous:** AI supports teachers rather than replacing them.
- **Human Review:** Teachers retain control over final counselling responses.
- **No Automated Counselling Decisions:** AI suggestions are not intended to replace professional human judgment.
- **Context-Aware Suggestions:** Responses are generated using relevant conversation context.

---

## 📊 Google Technologies Integration

MindEase incorporates Google technologies to support analytics, visualization, and potential cloud deployment.

| Technology | Purpose | Application |
|---|---|---|
| **Google Analytics 4 (GA4)** | Usage analytics | Monitor platform engagement and adoption |
| **Google Charts** | Data visualization | Display counselling statistics and trends |
| **Google Cloud** | Cloud deployment target | Potential deployment using App Engine or Compute Engine |

### Google Analytics 4 (GA4)

Used to understand platform engagement and usage patterns.

Possible metrics include:

- Active users
- Session frequency
- Feature engagement
- Platform adoption

Counselling message content and sensitive student information should not be sent to analytics.

### Google Charts

Used in the Admin Dashboard to visualize:

- Counselling request status (Pending / Responded / Ended)
- Category-wise counselling activity
- Overall counselling trends
- Feedback and rating summaries

### Google Cloud

The application is designed with a backend and database architecture that can be adapted for cloud deployment.

Potential deployment options include:

- Google Cloud App Engine
- Google Compute Engine
- Google Cloud SQL for managed MySQL databases

*Note: Cloud deployment is a target architecture unless an actual deployment has been completed.*

---

## 🔐 Security and Privacy

MindEase aims to provide a secure and confidential counselling environment.

Security considerations include:

- **Role-Based Access Control (RBAC):** Restricts access based on Student, Teacher, and Admin roles.
- **Authentication:** Provides login and session-based access.
- **Confidential Conversations:** Counselling information is handled through the application.
- **Anonymous Requests:** Supports anonymity where the corresponding functionality is enabled.
- **SQL Injection Prevention:** Uses parameterized SQL queries for database operations.
- **Responsible Analytics:** Sensitive counselling message content should be excluded from analytics events and reports.

---

## 🧱 Tech Stack

| Layer | Technology |
|---|---|
| Frontend | HTML5, CSS3, JavaScript |
| Backend | Python, Flask |
| Database | MySQL |
| AI Integration | Gemma AI through Ollama |
| Analytics | Google Analytics 4 |
| Visualization | Google Charts |
| Excel Processing | Pandas, OpenPyXL |
| Development Tools | VS Code, Git, GitHub |
| Cloud Target | Google Cloud |

---

## 📂 Project Structure

```text
MindCloud/
│
├── app.py                  # Main Flask application
├── database.sql            # Database schema and initial data
├── gemma_ai.py             # Gemma AI integration
├── requirements.txt        # Python dependencies
├── google_tech_used.txt    # Google technology details
│
├── static/
│   └── style.css           # Application styles
│
├── templates/
│   ├── student/            # Student interface templates
│   ├── teacher/            # Teacher interface templates
│   └── admin/              # Admin interface templates
│
└── README.md               # Project documentation
```

---

## ⚙️ Setup and Installation

### Prerequisites

Install the following before running the application:

- Python 3.9 or later
- MySQL Server
- Git
- Ollama (for local Gemma AI functionality)

### 1. Clone the Repository

```bash
git clone https://github.com/keerthanam0905-22/MindCloud.git

cd MindCloud
```

### 2. Create a Virtual Environment

```bash
python -m venv venv
```

Activate it on Windows:

```powershell
venv\Scripts\activate
```

For macOS/Linux:

```bash
source venv/bin/activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure the MySQL Database

1. Start your MySQL server.
2. Create the database required by the application.
3. Execute the SQL statements in `database.sql`.
4. Open `app.py` and configure the database connection settings.

Example MySQL import command:

```bash
mysql -u your_username -p mindease_db < database.sql
```

Replace `your_username` and `mindease_db` with your actual MySQL username and database name.

**Important:** Never commit database passwords, API keys, or other secrets to GitHub. Use environment variables or a local `.env` file for sensitive configuration where supported.

### 5. Configure Ollama and Gemma AI

Install Ollama and download the Gemma model used by your application.

For example:

```bash
ollama pull gemma:2b
```

Start the model:

```bash
ollama run gemma:2b
```

Use the exact model name configured in `gemma_ai.py`. If your project uses another Gemma model, replace `gemma:2b` accordingly.

### 6. Run the Application

```bash
python app.py
```

Open the local application address displayed in your terminal. For a typical Flask development configuration, this may be:

```text
http://127.0.0.1:5000
```

---

## 🧪 Demo Roles

MindEase supports three primary user roles:

| Role | Main Capabilities |
|---|---|
| **Student** | Submit counselling requests, continue conversations, respond to teacher requests, and provide feedback |
| **Teacher** | Manage counselling requests, upload academic records, generate AI-assisted drafts, and export reports |
| **Admin** | Manage users, assign teachers, monitor counselling activity, and view analytics |

Demo accounts may be configured in the database for demonstration purposes.

---

## 🌟 Key Highlights

- **Privacy-Conscious Design:** Focuses on confidentiality in student counselling interactions.
- **Continuous Support:** Enables follow-up conversations instead of isolated counselling sessions.
- **Proactive Intervention:** Connects academic performance monitoring with counselling workflows.
- **Ethical AI Assistance:** Uses Gemma AI to support teachers while keeping humans in control.
- **Data-Driven Insights:** Uses analytics and visualizations to understand institutional counselling activity.
- **Scalable Architecture:** Uses Flask and MySQL with a potential path to cloud deployment.

---

## 🏁 Conclusion

MindEase bridges the gap between academic performance, student well-being, and structured counselling.

By combining human guidance, responsible AI assistance, and data-driven insights, the platform provides an organized approach to student support in educational institutions.

**MindEase — Combining human empathy, responsible AI, and data analytics for healthier educational communities.**

---

## 🔗 Repository

[**View MindEase on GitHub**](https://github.com/keerthanam0905-22/MindCloud)
---

