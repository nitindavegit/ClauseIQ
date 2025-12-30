# ClauseIQ – AI-Powered Multi-Agent Contract Risk Analyzer

ClauseIQ is an AI-driven, multi-agent system that automates contract review by extracting clauses, evaluating legal and financial risks, and generating executive-ready summaries — all within minutes.

It is designed for founders, procurement teams, legal-ops professionals, and decision-makers who need clarity **before signing** contracts, without spending hours on manual review.

---

## 🚀 Problem Statement

Contract review is slow, tedious, and expensive.

Organizations signing vendor agreements, SaaS licenses, NDAs, and partnership contracts must identify legal and financial risks before approval. This traditionally requires manual, clause-by-clause reading by legal experts — a process that does not scale.

As a result:
- Teams spend hours reviewing documents
- Risky clauses are often overlooked
- Contracts are signed with hidden liabilities
- Legal and procurement teams become bottlenecks

Manual review does not scale. More contracts mean more risk and more delays.

---

## 💡 Solution Overview

**ClauseIQ** applies a **multi-agent AI architecture** to automate contract understanding.

When a user uploads a contract PDF, ClauseIQ automatically:

1. Extracts and structures contract clauses  
2. Evaluates legal and financial risks per clause  
3. Generates an executive-level summary for decision-makers  

Users can then ask grounded follow-up questions such as:
- *Which clauses are high risk?*
- *What should we renegotiate?*
- *Explain the indemnification clause*

ClauseIQ maintains **session memory**, ensuring answers are strictly based on the uploaded contract — not hallucinations.

---

## 🧠 Multi-Agent Architecture

ClauseIQ is built using **Google’s Agent Development Kit (ADK)**.  
It is not a single monolithic model, but a **team of specialized agents** coordinated by a Root Agent.

| Agent | Responsibility |
|------|----------------|
| Extractor Agent | Reads PDFs and extracts structured clauses |
| Risk Analyst Agent | Evaluates legal & financial risk per clause |
| Reporter Agent | Generates executive-style summaries |
| Root Agent | Orchestrates agents and handles user queries |

---

## 🔹 Agent Responsibilities

### 🧾 Extractor Agent
- Reads uploaded PDF using ADK artifact loader
- Outputs structured JSON:
  - Clause ID
  - Title
  - Content
  - Category (payment, termination, liability, IP, etc.)

### ⚠️ Risk Analyst Agent
- Analyzes each clause for business and legal exposure
- Assigns risk levels: **Low / Medium / High**
- Identifies issues such as:
  - Unlimited liability
  - Auto-renewal traps
  - One-sided indemnities
  - Perpetual IP rights
  - Penalty clauses
- Provides renegotiation recommendations

### 📊 Reporter Agent
- Synthesizes extracted data into a **business-friendly executive summary**
- Highlights:
  - Overall risk profile
  - Critical issues
  - Negotiation redlines

### 🧠 Root Agent
- User-facing coordinator
- Executes pipeline automatically after PDF upload
- Handles follow-up questions using session memory
- Prevents re-processing of documents

---

## 🛠 Tools & Utilities

ClauseIQ leverages ADK tools for grounded reasoning:

| Tool | Purpose |
|----|--------|
| `load_artifacts_tool` | Reads uploaded contract PDFs |
| `load_memory_tool` | Stores clauses, risks, and summaries |
| `GoogleSearchTool` | Optional external legal/factual lookups |

---

## ⚙️ Technical Implementation

### Model Configuration
- **Model:** Gemini 2.5 Flash Lite
- **Retries:** 5 (exponential backoff)
- **Handled Errors:** 429, 500, 503, 504

---

### Agent Outputs

#### Extractor Agent
- Output: JSON array of clauses
- Categories:
  - payment
  - termination
  - liability
  - IP
  - confidentiality
  - renewal
  - indemnification
  - warranty
  - general

#### Risk Analyst Agent
- Output: JSON array with risk assessments
- Risk levels: `low`, `medium`, `high`
- Analysis factors:
  - One-sided terms
  - Unlimited liability
  - Auto-renewals
  - Penalties
  - IP ownership risks

#### Reporter Agent
- Output: Executive summary
- Structure:
  - Overall risk rating
  - Contract overview (4–6 sentences)
  - Top critical issues (3–5 bullets)
  - Negotiation recommendations / redlines

---

## 🖼️ System Mind Map

![ClauseIQ Architecture Mindmap](https://storage.googleapis.com/kaggle-writeups/47612/media/ff460f4202ba8871414a9f4f218722a2.png)

---

## 🎥 YouTube Demo

📺 **Watch the full demo here:**  
https://youtu.be/k825KadzE4M

---

## 📈 Usage Flow

1. Upload a contract PDF via ADK Web interface  
2. Ask:  
   > *Analyze this contract and summarize the risks*  
3. Follow-up questions:
   - *Which clauses are high risk and why?*
   - *What should we renegotiate before signing?*
   - *Explain the indemnification clause*

ClauseIQ maintains memory across the session, so answers remain grounded in the uploaded document.

---

## 🔧 Setup Instructions

### Requirements
```bash
pip install google-adk google-genai pymupdf
