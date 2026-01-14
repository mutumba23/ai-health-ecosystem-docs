# 🧩 Global Prompting & Persona Strategy

### Architectural Standards for Multi-Agent Health Orchestration

## 📋 Overview

This document outlines the core principles used to design and synchronize the prompts across the **Insight Engine**, **AI Architect**, and **AI Chef**. To ensure the ecosystem functions as a unified professional platform, all prompts adhere to a centralized strategy focusing on clinical tone, data integrity, and linguistic precision.

---

## 🏛️ The "Clinical Analyst" Persona

Every agent in the system inherits a shared persona to ensure a seamless user experience. This persona is defined by three pillars:

1.  **Analytical Objectivity:** Insights are derived strictly from biometric data and longitudinal trends, avoiding speculative health advice.
2.  **Contextual Continuity:** Agents are instructed to acknowledge "State" (e.g., current protocol phase and historical milestones) to avoid a "stateless" or repetitive feel.
3.  **Linguistic Mapping (sv-SE):** All outputs are localized for the Swedish market, using professional health terminology such as _Metabolisk Trend_, _Energinivå_, and _Aptitrespons_.

---

## 🛠️ Technical Design Patterns

### 1. Structured JSON Guardrails

To prevent workflow failures in n8n, every system prompt enforces a strict **JSON-only** response schema. This allows for:

- **Direct Database Injection:** AI-calculated scores are written back to storage without manual parsing.
- **Modular Hand-offs:** The output of the _Insight Engine_ serves as the structured input for the _AI Architect_.

### 2. Recursive Context Injection

We solve the "LLM Amnesia" problem by injecting previous analytical results back into the system prompt.

- **Pattern:** `### PREVIOUS ANALYTICAL MILESTONES`
- **Impact:** This enables the AI to detect **Physiological Adaptation** (plateaus) by comparing current data against its own previous expert summaries.

### 3. Chain-of-Thought (CoT) Reasoning

Prompts are designed to force "Hidden Reasoning." Before generating the final report, the AI is instructed to:

1.  Verify biometric data integrity.
2.  Compare current velocity against historical baselines.
3.  Calculate the variance before drafting the narrative summary.

---

## 📥 Schema Mapping & Input Normalization

To maximize token efficiency and reasoning accuracy, raw data is normalized in n8n before reaching the AI:

| Input Data Type        | Normalization Method      | Purpose                                      |
| :--------------------- | :------------------------ | :------------------------------------------- |
| **Biometric Logs**     | 21-Day Rolling Window     | Trend detection without context bloat.       |
| **Subjective Signals** | 1-10 Scaled Normalization | Uniformity across different user inputs.     |
| **Protocol Phases**    | Date-Based Epochs         | Identifying physiological adaptation points. |

---

## 🛡️ Privacy & Safety Constraints

To maintain data sovereignty and professional standards, the following constraints are hard-coded into the global strategy:

- **Anonymization:** No PII (Personally Identifiable Information) or specific clinical drug names are processed within the prompt logic; only biometric "signals" and "protocol phases."
- **Verification:** The **AI Chef** is required to perform a "Self-Audit" of macro-calculations before finalizing recipe outputs.

---

**Related Documentation:**

- [Case Study: Recursive AI Memory](../case-studies/recursive-ai-memory.md)
- [Case Study: Physiological Adaptation Logic](../case-studies/adaptation-logic.md)
- [Case Study: Prompt Engineering AI Architect](../case-studies/prompt-engineering-ai-architect.md)
- [Case Study: Prompt Engineering AI Chef](../case-studies/prompt-engineering-chef.md)
