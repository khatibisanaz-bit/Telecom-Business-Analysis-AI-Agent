# Telecom-Business-Analysis-AI-Agent

This project implements a Business Analysis AI Agent in n8n to automate the intake, qualification, enrichment, and reporting of business analysis requests.
The workflow is designed around a two-stage decision process:
Qualification stage to assess whether the request is complete enough for analysis.
Insight generation stage to produce a structured, decision-ready business analysis report using retrieval-augmented generation.

Form Trigger
   ↓
AI Qualification Agent
   ↓
Structured Output Parser
   ↓
Completeness Check (< 70)
   ├── Request More Info / Notify
   └── Continue BA Pipeline
           ↓
      Qdrant Search
           ↓
      AI BA Insight Agent
           ↓
      Structured Output Parser
           ↓
      Format BA Report
           ↓
      Send Email
           ↓
      Log to Qdrant KB
