# 🍳 Case Study: The AI Chef & Nutritional Engineer

### Deterministic Recipe Synthesis & Mathematical Calorie Mapping

## 📋 The Challenge: The "Creative vs. Precise" Paradox

Standard LLMs are excellent at writing recipes but notoriously poor at mathematics. In a clinical weight-management context, "roughly 500 calories" is not acceptable. The challenge was to force an LLM to act as a **Deterministic Calculator** that only uses a specific, pre-vetted ingredient database while hitting an exact caloric target (±3%).

---

## 🛠️ The Solution: The "Calorie Bridge" Algorithm

I developed a proprietary prompting framework called the **Calorie Bridge**. This ensures that even if the AI selects a low-calorie meal type (like a soup or wok), the final output matches the metabolic requirements set by the Insight Engine.

### 1. The Database Constraint

The AI is forbidden from "hallucinating" ingredients. It is injected with a **CSV-string database** and must use specific IDs. This ensures that the shopping list generated for **Microsoft To-Do** matches real-world store items and pre-calculated nutritional values.

### 2. Priority-Based Gap Closure

If the base ingredients (Protein + Starch + Veg) fall short of the `target_batch_calories`, the AI must follow a strict **Priority Hierarchy** to close the gap:

- **Priority 1 (Liquids):** Grädde (Cream) or Kokosmjölk (Coconut Milk) to create sauces.
- **Priority 2 (Solid Fats):** Smör (Butter) or Ost (Cheese) for enrichment.
- **Priority 3 (Pure Oils):** Rapsolja (Rapeseed oil) as a final mathematical balance.

---

## 🧠 Technical Implementation: Multimodal Output

The **AI Chef** is a multi-step orchestration node in n8n that produces three distinct types of data simultaneously:

### A. The Mathematical Schema (JSON)

The AI outputs a strict JSON object. This ensures n8n can parse the data to calculate the exact portion weight for the user using the formula:
`Individual_Portion = (Target_Kcal / Total_Batch_Kcal) * Total_Batch_Weight`.

### B. The Visual Prompt (Gemini Nano Banana)

The Chef generates a high-end, English-language image prompt focusing on "Scandinavian aesthetic and natural lighting". This is passed to the **Gemini Nano Banana** model to create the professional food photography seen in the final reports.

### C. The Localized UX (Swedish)

While the technical keys remain in English for system compatibility, all user-facing content (instructions, taste profiles, and presentation notes) is synthesized in professional-grade Swedish (`sv-SE`).

---

## 💻 Logic Snippet: The Internal Checksum

To ensure accuracy, the System Message enforces an internal mathematical verification process before the final JSON is emitted:

1.  **Build Table:** `ingredient | grams | kcal_per_100g | calculated_kcal`.
2.  **Verify:** Perform a final checksum of the sum.
3.  **Adjust:** If outside the ±3% tolerance, adjust the "Bridge" ingredients and retry.

---

## 📊 Results & Impact

- **Clinical Accuracy:** Achieved a consistent variance of less than 3% from target calories across 50+ meal cycles.
- **Automated Logistics:** Direct integration with the **Microsoft Graph API** means the "Ingredients" array is converted into a sorted shopping list in under 2 seconds.
- **High Engagement:** The combination of **Gotenberg PDF rendering** and AI-generated imagery resulted in a "professional-grade" application experience delivered entirely via email.

---

**Technical Keywords:** `Deterministic AI`, `Constraint-Based Prompting`, `n8n Orchestration`, `JSON Schema Enforcement`, `Multimodal Synthesis`, `Calorie Mapping`.
