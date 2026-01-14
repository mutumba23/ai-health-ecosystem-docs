# 🧠 System Overview: The Insight Engine

### Technical Documentation for the Metabolic Analysis & Recursive Feedback Loop

## 📖 Purpose

The **Insight Engine** is the analytical core of the ecosystem. It transforms raw biometric data and subjective user logs into a structured medical-narrative report. Unlike standard fitness trackers, this engine identifies long-term trends such as **Dose Fatigue** and maintains **Analytical Continuity** by reading its own historical conclusions.

---

## 🛠️ Technical Workflow Breakdown

### 1. Multi-Layer Data Ingestion

The workflow aggregates three distinct data layers to provide the AI with a complete longitudinal context:

- **Historical Treatment Record:** The entire history since logging began (Dose titration history, weight trends, and milestones).
- **High-Resolution Monthly Logs:** Every daily data point from the current month (Appetite, Energy, Sleep, Nutrition Compliance).
- **Recursive Memory:** The system fetches the `ai_insight_brief` and `ai_scores` generated in the _previous_ execution to ensure analytical continuity.

### 2. The Reasoning Layer (Gemini 2.5 Pro)

We utilize **Gemini 2.5 Pro** for this engine due to its superior performance in complex mathematical reasoning and nuanced Swedish linguistic synthesis. The AI performs:

- **Multi-Epoch Comparison:** Comparing the current dose effectiveness against all previous dosage periods.
- **Dose Fatigue Detection:** A specialized logic gate that flags "Yes" ONLY IF weight loss has slowed by >30% while appetite suppression scores are simultaneously degrading.
- **Efficiency Calculation:** A 1-100 score derived from the ratio of weight loss velocity relative to caloric intake and hormonal suppression.

### 3. The Recursive Feedback Loop

To solve the "Stateless AI" problem (where AI forgets previous context), this workflow implements a professional feedback loop:

1.  **Generate:** AI produces a "Short Brief" and specific performance scores.
2.  **Commit:** n8n writes these strings back to the **Source of Truth** (Google Sheets/Database).
3.  **Recall:** On the next execution, these previous insights are injected into the System Prompt as "Historical Expert Assessments," ensuring the AI doesn't contradict itself and tracks progress accurately over months.

---

## 📄 Output Generation & Delivery

The engine delivers a polished, dual-channel user experience:

- **Responsive HTML Email:** A modern, mobile-first summary delivered directly to the user's inbox for immediate review.
- **Gotenberg PDF Pipeline:** The system passes a styled HTML string to a local **Gotenberg** Docker container. This renders a high-definition PDF record that serves as a professional health log.
- **Language:** Full Swedish localization (`sv-SE`) using medically-cautious yet supportive terminology.

---

## 💡 Key Logic: Dose Fatigue Algorithm

> **Logic Definition:** > `IF (Current_Week_Loss < (Previous_Epoch_Avg * 0.70)) AND (Avg_Appetite > Previous_Epoch_Avg)`  
> **Result:** Trigger "Dose Fatigue" status, alerting the user that physiological adaptation may be occurring.

---

## 🔧 Integration Specs

- **Orchestrator:** n8n
- **Model:** Gemini 2.5 Pro
- **Data Sources:** Google Sheets API, Google Fit
- **Infrastucture:** Dockerized Gotenberg (Port 3000), Gmail API (OAuth2)
