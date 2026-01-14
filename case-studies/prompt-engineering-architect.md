# 📝 Case Study: The Meal Architect's Logic

### Multi-Constraint Optimization for Family Nutrition & Scheduling

## 📋 The Strategy: Rule-Based Culinary Architecture

The **Meal Architect** is the strategic layer of the ecosystem. Unlike a simple recipe generator, it operates under a strict set of **Heuristics** (rules of thumb) that balance metabolic data from the Insight Engine with the chaotic reality of family life. It functions as a constraint-satisfaction engine, ensuring that every meal is both nutritionally optimal and logistically feasible.

---

## 🏗️ Prompt Architecture Breakdown

### 1. Dynamic Calorie Allocation (Zero-Math Principle)

To prevent "hallucinated" nutritional data, the system removes the burden of calculation from the LLM.

- **Pre-Calculated Units:** Calories are assigned to four specific "Units" (Member 1, Member 2, Member 3, Member 4) via n8n nodes before reaching the AI.
- **Batch Totals:** The prompt provides the AI with exact totals (e.g., _2886 kcal for weekday batches_) and "Subtraction Overrides" for nights where a family member is away.
- **Impact:** This ensures 100% accuracy in macro-tracking across the entire week.

### 2. Strategic Planning Heuristics

The Architect analyzes the family schedule to apply specific logistical rules:

- **The Time-Crunch Rule:** If a calendar event (e.g., Hockey, Sports) is detected late in the evening, the AI is restricted to "Ultra-Fast" or "Make-Ahead" meal types.
- **The Athlete Rule:** High-activity days for the children trigger a pivot toward high-glycemic carbohydrates and lean proteins.
- **Metabolic Pivot:** If the Insight Engine flags "Dose Fatigue," the Architect automatically enters **"STRICT"** mode, prioritizing high-protein and low-volume ingredients.

### 3. Culinary Diversity & Guardrails

To maintain long-term sustainability, the prompt enforces strict variety rules:

- **Protein Rotation:** No repeating a primary protein or base (pasta, rice, potato) within a 48-hour window.
- **The Seafood Mandate:** Exactly one seafood-based meal per week to ensure omega-3 intake.
- **Kid-Friendly Guardrails:** Logic specifically forbids "everything mixed together" dishes on nights where energy is low, respecting the family's "Picky Eater" ratings.

---

## 📥 Input & Output Structure

### The Input (userMessage)

The system uses a **Template Node** to pass a curated data packet:

- **Schedule Context:** A joined list of specific family activities for the upcoming 7 days.
- **Family Food Ratings:** A CSV-style list of ingredients rated 1–5, allowing the AI to prioritize "Crowd Pleasers" while avoiding low-rated ingredients.
- **Insight Trigger:** The current metabolic status (e.g., "Plateau" or "Linear") which dictates the weekly strategy.

### The Output (API-Grade JSON)

The Architect functions as a **REST API**. It is forbidden from providing preamble or conversational text. It outputs a raw JSON array of 7 objects, which serves as the "blueprint" for the **AI Chef** and the **Microsoft To-Do** shopping list.

---

## 💻 Logic Snippet: The "Chef's Audit"

> _"You are a REST API. Output ONLY the raw JSON array. Every day must be accounted for. Use exact Swedish ingredient names provided in the ratings list to ensure database consistency."_

---

## 🔧 Technical Specs

- **Orchestrator:** n8n
- **Model:** Gemini 2.5 Pro
- **Integration:** Google Calendar (Schedule), Google Sheets (Ratings), Microsoft Graph (Output)
- **Localization:** Full `sv-SE` (Swedish) synthesis.

---

**Technical Keywords:** `Constraint-Satisfaction`, `Heuristic Planning`, `JSON API Modeling`, `n8n Orchestration`, `Multimodal AI`.
