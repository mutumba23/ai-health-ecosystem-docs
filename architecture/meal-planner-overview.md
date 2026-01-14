# 🏗️ System Overview: The AI Architect & Chef

### Technical Documentation for Context-Aware Meal Planning & Multimodal Recipe Synthesis

## 📖 Purpose

The **AI Architect & Chef** workflow is the "Execution Arm" of the ecosystem. It translates metabolic insights from the **Insight Engine** into a week of culinary action. By cross-referencing health requirements with real-world constraints (family calendars and taste preferences), it ensures that nutrition remains optimal without manual planning overhead.

---

## 🛠️ Technical Workflow Breakdown

### 1. The Contextual Handshake

The **AI Architect** node aggregates four specific data streams before generation:

- **Metabolic Directives:** Current "Efficiency Scores" and "Dose Fatigue" status from the Insight Engine.
- **Family Preferences:** A "Source of Truth" database containing liked/disliked ingredients and restrictions.
- **Temporal Constraints:** Google Calendar integration to identify "Busy Nights" (<15 min meals) vs. "Open Nights" (complex cooking).
- **Nutritional Guardrails:** Dynamic macro-targets adjusted based on current weight loss velocity.

### 2. Tiered Multimodal Agent Logic

To ensure high-quality output, the workflow splits the creative process between three specialized personas:

#### **Stage A: The Architect (Strategic Planning)**

- **Task:** Creates a 7-day high-level menu.
- **Logic:** Pivots strategy (e.g., "High-Protein/Low-Volume") if Dose Fatigue is detected.
- **Model:** **Gemini 2.5 Pro** (Complex constraint-satisfaction).

#### **Stage B: The Chef (Recipe Synthesis)**

- **Task:** Expands the menu into 7 full-scale recipes with instructions and macro-audits.
- **Model:** **Gemini 3 Flash** (Speed and creative content generation).

#### **Stage C: The Food Photographer (Visual Synthesis)**

- **Task:** Generates high-fidelity, gourmet-style previews for every recipe to enhance user engagement.
- **Model:** **Gemini (Nano Banana)**.
- **Implementation:** Uses a descriptive prompt-pass from the Chef to ensure visual accuracy (e.g., "Medium-shot of a steaming Chicken Wok with broccoli and red peppers").

---

## 🚀 Final Mile: Multi-Channel Synchronization

Once recipes and images are validated, the system performs a synchronized "Dispatch":

1.  **Microsoft To-Do Integration:** A "Shopping List" is automatically populated via the **Microsoft Graph API**, organized by grocery aisle.
2.  **Multimodal Document Rendering:** The AI-generated images are embedded directly into the recipe pages.
3.  **Gotenberg PDF Dispatch:** A beautifully formatted "Weekly Recipe Book" is rendered via a local Docker container and attached to a final summary email via Gmail.

---

## 💡 Key Innovation: The "Chef's Audit"

> **The Problem:** AI sometimes "hallucinates" ingredients or ignores calorie constraints.  
> **The Solution:** A dedicated **Audit Node** within the Chef workflow. After the recipe is generated, a separate prompt-pass validates that the ingredients match the calculated calories/macros before the PDF is allowed to be rendered.

---

## 🔧 Integration Specs

- **Orchestrator:** n8n
- **Models:** Gemini 2.5 Pro (Planning), Gemini 3 Flash (Recipes), Nano Banana (Imaging)
- **APIs:** Microsoft Graph (To-Do), Google Calendar, Gmail
- **Infrastructure:** Gotenberg (Local Docker Container)

---

**Related Documentation:**

- [Case Study: Prompt Engineering AI Architect](../case-studies/prompt-engineering-architect.md)
- [Case Study: Prompt Engineering AI Chef](../case-studies/prompt-engineering-chef.md)
