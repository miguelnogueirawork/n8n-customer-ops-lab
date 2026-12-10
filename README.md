# n8n Customer Ops Automation Lab

A collection of no-code/low-code workflows built with **n8n** to automate Customer Operations and Support tasks.

## 🎯 Purpose
This repository demonstrates how to build scalable, automated workflows using n8n. The goal is to reduce manual triage time, ensure SLAs are met, and use AI to generate consistent customer communications.

## 📂 Repository Structure
- `workflows/`: Exported n8n workflow JSON files.
- `test-cases/`: Documentation of test scenarios (to ensure workflows are safe before going live).

## 🔍 Workflow Highlights

### 1. Churn Risk Triage & AI Response
**File:** `workflows/churn_risk_triage.json`

**The Problem:** When an Enterprise customer opens multiple tickets and is frustrated, the support team needs to respond quickly to prevent churn. Manually triaging these takes time.

**The Solution:** This n8n workflow:
1. Ingests customer data (simulated CRM export).
2. Calculates a Health Score (0-100) based on tickets, recency, and sentiment.
3. If the risk is high, it calls the **Groq API (LLM)** to generate a personalized retention email and an internal action plan for the support team.

<img width="1242" height="402" alt="image" src="https://github.com/user-attachments/assets/680646a5-5363-4ac4-8d32-81dc769b5c81" />


## 🛠️ Tech Stack
- **n8n** (Self-hosted via Docker on Linux)
- **Groq API** (LLM inference)
- **JavaScript** (Node.js code nodes inside n8n)

## 🚀 How to Run
1. Run n8n locally (or on a server):
   `docker run -d --name n8n -p 5678:5678 n8nio/n8n`
2. Open n8n in your browser (`http://localhost:5678`).
3. Import the workflow JSON from the `workflows/` folder.
4. Add your Groq API key to the HTTP Request node.
5. Run the workflow.
