# 🥗 AI Metabolic Health & Nutrition Ecosystem

### An End-to-End Multi-Agent Platform for Clinical Health Optimization

[![n8n](https://img.shields.io/badge/Orchestration-n8n-FF6C37?logo=n8n&logoColor=white)](https://n8n.io/)
[![Gemini](https://img.shields.io/badge/AI-Gemini%202.5%20Pro-blue?logo=google-gemini&logoColor=white)](https://deepmind.google/technologies/gemini/)
[![Docker](https://img.shields.io/badge/Infrastructure-Docker-2496ED?logo=docker&logoColor=white)](https://www.docker.com/)

## 📖 Project Overview

This ecosystem is a sophisticated automation platform designed to bridge the gap between raw health biometrics and actionable daily life. Built to optimize **complex metabolic health protocols**, it translates passive health data (biometrics, sleep, activity) and subjective feedback (satiety, energy levels) into clinical-grade insights and contextual family meal plans.

### 🔐 Privacy & Source Code Notice

> **Note:** To protect personal health information (PHI) and family privacy, this public repository currently hosts the **Architectural Documentation**, **Logic Schemas**, and **Case Studies**. The full source code and n8n JSON schemas are undergoing refactoring for data anonymization and will be released in the `/scripts` and `/workflows` directories once complete.

## 🏗️ System Architecture & Data Flow

The ecosystem operates in four distinct stages, moving from raw data ingestion to high-level AI reasoning and execution.

### 1. Data Ingestion & Synchronization (The Foundation)

Before the AI agents engage, the system maintains a "Single Source of Truth" by synchronizing passive biometrics and subjective user feedback into a centralized historical record.

<details> <summary>📸 View Health Data Aggregator Workflow</summary>
<br>
<img src="architecture/diagrams/01-log-health-data.png" alt="Health Data Aggregator" width="100%"> 
</details>

- **Passive Biometrics:** Automated daily synchronization from **Google Fit API**, capturing high-resolution metrics including Steps, Sleep duration, Weight, Calories burned, BMR and Activities via scheduled cron-triggers.
- **Data Normalization:** A specialized JavaScript node calculates daily variances and handles data type conversion to ensure consistency before the records are committed to the database.

<details> <summary>📸 View Telegram Subjective Logger Workflow</summary>
<br>
<img src="architecture/diagrams/02-telegram-data-logger.png" alt="Telegram Data Logger" width="100%"> 
</details>

- **Subjective Feedback & Quantified Self:** A custom **Telegram Bot** interface prompts the user for daily qualitative data—**Energy Levels**, **Appetite**, **Digestive Health**, and **Nutrition Compliance**, using localized Swedish prompts.
- **Interactive UX & Callback Logic:** Implements an asynchronous "one-tap" logging experience using **n8n Callback Switch nodes**. This allows users to submit $1-5$ Likert-scale values via inline buttons, significantly reducing data entry friction.
- **Unstructured Data Capture:** Following the numerical log, the bot accepts **free-text input** for specific observations (e.g., _"Fruktansvärt ont i magen"_). This raw commentary is synchronized as a "Context Note" in the database.
- **Semantic Analysis:** The **Insight Engine** performs natural language processing on these notes, allowing the AI to correlate subjective physical symptoms with objective biometric shifts to identify protocol side effects or physiological adaptation.

## 🏗️ The Three-Tier AI Agent Architecture

Once the data is synchronized, the system utilizes specialized "AI Agents" to ensure separation of concerns and high reasoning accuracy:

### 2. The Insight Engine (The Brain)

<details> <summary>📸 View Insight Engine Workflow Diagram</summary>

<img src="architecture/diagrams/03-ai-healht-insights.png" alt="Insight Engine Workflow" width="100%"> </details>

- **Workflow:** [System Overview: Insight Engine](architecture/insight-engine-overview.md)
- **Core Logic:** Performs **Full Longitudinal Analysis** by aggregating multi-year physiological data alongside high-resolution biometrics from the current tracking cycle.
- **Recursive Feedback Loop:** Implements an "Analytical Continuity" system where AI-generated biomarkers and narrative briefs are written back to the source database to maintain context across different **Protocol Phases**.
- **Predictive Projections:** Cross-references current metabolic velocity against a separate **Target & Milestones Schema** to calculate estimated completion dates for physiological goals.
- **High-Fidelity Output:** Generates a professional **Swedish Health Summary** delivered via responsive HTML email and a high-quality PDF (rendered via Gotenberg), providing the user with an immediate metabolic "state of the union."
- **Key Feature:** Automated **"Adaptation Detection"** and **Metabolic Efficiency scoring** based on historical performance baselines to identify when physiological plateaus occur.
- **Model:** **Gemini 2.5 Pro** (Optimized for Swedish narrative synthesis and multi-epoch reasoning).

### 3. The AI Architect (The Planner)

<details> <summary>📸 View Meal Planner Workflow Diagram</summary>

<img src="architecture/diagrams/04-meal-planner.png" alt="Meal Planner Workflow" width="100%"> </details>

- **Workflow:** [System Overview: Meal Planner](architecture/meal-planner-overview.md)
- **Core Logic:** Consumes the Insight Engine's output to dynamically adjust **Nutritional Constraints** for the upcoming week. It intelligently balances macro-nutrient requirements with family calendars and dietary preferences.

### 4. The AI Chef & Delivery (The Executor)

- **Workflow:** [System Overview: Meal Planner](architecture/meal-planner-overview.md)
- **Core Logic:** Generates 7 precise recipes, audits them for **Macro-Accuracy** against the Architect's constraints, and synchronizes data across **Microsoft To-Do**, **Gotenberg PDF Generator**, and **Gmail**.
- **Visual Synthesis:** Integrates Gemini (Nano Banana) to generate high-fidelity, gourmet-style visual previews for every recipe, enhancing meal engagement and aesthetic presentation.

## ⚙️ Technical Foundation

### 🌐 Infrastructure & Deployment
The ecosystem is architected for **High Availability** and **Data Persistence**:
* **Environment:** Self-hosted on a **Virtual Private Server (VPS)** running Ubuntu 24.04 LTS.
* **Containerization:** Fully orchestrated via **Docker Compose** to ensure environment parity and simplified scaling.
* **Persistence:** Localized volume mapping for health databases and n8n binary data, ensuring zero data loss during container restarts.

### 🛠️ Technical Stack & Integrations

| Layer               | Technology                                                                                           | Deployment Details                                                                 |
| :------------------ | :--------------------------------------------------------------------------------------------------- | :--------------------------------------------------------------------------------- |
| **Infrastructure** | **Ubuntu 24.04 LTS** | Hardened **Virtual Private Server (VPS)** with SSH-key authentication              |
| **Orchestration** | **n8n** | Self-hosted via **Docker Compose** for persistence and high availability           |
| **AI Models** | **Gemini 2.5 Pro** (Analysis) & **Gemini 2.5 Flash** (Creative/Recipes)                                | Multi-agent reasoning utilizing long-context physiological analysis                |
| **Visual AI** | **Nano Banana** | High-fidelity gourmet recipe visualization for meal engagement                     |
| **Data Sources** | **Google Fit API**, Google Sheets, Telegram Bot API                                                  | OAuth2-secured biometric sync and low-friction 1-5 Likert scale logging            |
| **Privacy Layer** | **Gotenberg** | On-premise Docker instance for **secure, private PDF generation** |
| **Ecosystem** | **Microsoft Graph API**, Gmail API, Google Calendar                                                  | Automated family meal-prep sync to Microsoft To-Do and Gmail                       |

### 🔒 Security & Privacy Architecture

Given the clinical and personal nature of metabolic telemetry, the system is built on a "Privacy-First" infrastructure:

* **Hardened Perimeter:** The ecosystem is hosted on a private **VPS** utilizing **SSH Key-only authentication** and a **UFW (Uncomplicated Firewall)** configuration, restricting access solely to essential n8n and webhook ports.
* **On-Premise Document Processing:** All Health Reports and Meal Plan PDFs are rendered locally via a **Gotenberg Docker container**. This ensures that raw biometric data never leaves the private network for document generation.
* **Encrypted Data Transit:** All external API communications (Google Fit, Microsoft Graph, Gemini) are handled via **TLS-encrypted** endpoints with secrets managed securely through **n8n environment variables**.
* **Data Anonymization:** The public repository's logic is decoupled from personal identifiers, utilizing a **Schema-First** approach that allows for analytical execution without exposing the underlying PII (Personally Identifiable Information).

## 🔬 Featured Case Studies

Explore the "Hard Problems" solved in this project:

1.  **[Physiological Adaptation Logic](case-studies/adaptation-logic.md):** How the system uses recursive memory and epoch-comparison to identify metabolic plateaus and signal when a protocol adjustment is required.
2.  **[Recursive AI Memory & State Management](case-studies/recursive-ai-memory.md):** Implementing a "Single Source of Truth" where previous AI-generated milestones inform future analytical continuity, preventing "context drift" in long-term tracking.
3.  **[Secure On-Premise Document Pipeline](case-studies/secure-pdf-generation.md):** A deep dive into using Gotenberg within a hardened local container to ensure sensitive health telemetry is rendered into professional reports without ever leaving the private network.

## 🖼️ System Outputs & UI

The ecosystem delivers high-fidelity, actionable outputs across multiple platforms, closing the loop between data collection and behavioral execution:

<table>
  <thead>
    <tr>
      <th width="50%">Health Insight Report</th>
      <th width="50%">Automated Meal Prep PDFs</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td valign="top">
        <img src="./samples/health-report-preview.png" width="100%">
        <br>
        <em>Deep metabolic analysis utilizing recursive AI memory for longitudinal trend detection.</em>
      </td>
      <td valign="top">
        <img src="./samples/recipe-preview.png" width="100%">
        <br>
        <em>Precision-audited recipes with AI-generated gourmet imagery rendered via Gotenberg.</em>
      </td>
    </tr>
    <tr>
      <th width="50%">Smart Shopping Lists</th>
      <th width="50%">Telegram Data Logger</th>
    </tr>
    <tr>
      <td valign="top">
        <img src="./samples/todo-list-preview.png" width="100%">
        <br>
        <em>Automated grocery synchronization via Microsoft Graph API for seamless family planning.</em>
      </td>
      <td valign="top">
        <img src="./samples/telegram-bot-preview.png" width="100%">
        <br>
        <em>Low-friction entry for structured 1-5 metrics and unstructured free-text clinical notes.</em>
      </td>
    </tr>
  </tbody>
</table>

## 📂 Repository Structure

- `architecture/`: High-resolution n8n workflow diagrams and system logic flows.
- `case-studies/`: Technical deep dives into JavaScript nodes and Prompt Engineering.
- `samples/`: Redacted examples of the generated Health Reports and Meal Plans.

## 🌟 Future Roadmap

- [x] **Predictive Modeling:** Completed implementation of automated milestone forecasting based on current metabolic velocity.
- [ ] **Retail Integration:** Automated shopping list sync with Swedish grocery APIs (ICA/Willys).
- [ ] **Biometric Scaling:** Integration with Continuous Glucose Monitor (CGM) live data for real-time glycemic response tracking.
- [ ] **Advanced Simulation:** Developing a "What-If" engine to simulate how protocol adjustments might shift projected milestone dates.

---

**Author:** Philip Nilsson
[Portfolio](https://philip-nilsson.vercel.app/)
| [LinkedIn](https://www.linkedin.com/in/philip-nilsson23/)
