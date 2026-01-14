# 🔄 Case Study: Recursive AI Memory

### Implementing "Analytical Continuity" via a Single Source of Truth (SSOT)

## 📋 The Challenge: The "Amnesia" Problem

Standard LLMs are stateless; every time a workflow runs, the AI starts with a blank slate. In a long-term health journey, this is a critical failure. If the AI forgets that it identified a "Stall" last week, it might give contradictory advice this week, destroying user trust and clinical accuracy.

The goal was to create a **Recursive Memory System** where the AI's previous conclusions are injected back into its future self, creating a "continuous thread" of expert assessment.

---

## 🛠️ The Solution: The Relational Feedback Loop

Instead of a complex Vector Database (RAG), I implemented a **Relational Feedback Loop** using n8n and Google Sheets as a structured "Source of Truth."

### The 4-Stage Memory Cycle:

1. **Extraction:** The workflow pulls the last 4-6 weeks of `ai_insight_brief` and `ai_scores` from the database.
2. **Context Injection:** These insights are formatted into a chronological "History Log" and injected into the System Prompt.
3. **Analysis:** Gemini 2.5 Pro reviews the _new_ data in the context of the _old_ insights.
4. **Commit:** The AI generates a new brief for the current week, which n8n writes back to the database, closing the loop.

---

## 🧠 Technical Implementation: Prompt Engineering for Memory

To ensure the AI treats its past self as a "Senior Consultant," I used a specific prompt structure to weigh historical insights over raw data.

### System Prompt Architecture:

```text
### ANALYTICAL CONTINUITY
You are not starting from scratch. Below are your own previous expert assessments:
{{$node["Get_History"].json["history_string"]}}

Your task is to validate if the trends identified in these previous briefs are continuing,
reversing, or accelerating. DO NOT contradict a previous "Milestone" unless the
current month's data shows a 2-sigma deviation.
```

---

### 💻 Technical Infrastructure (The n8n "Memory" Node)

I used a JavaScript Code Node to aggregate the historical rows into a single string that the AI can easily digest without wasting tokens.

```javascript
// n8n Code Node: Aggregating historical AI briefs for context injection
const history = $input.all();
let historySummary = "";

history.forEach((row, index) => {
  historySummary += `Week ${index + 1} (${row.json.date}): ${
    row.json.ai_insight_brief
  } (Efficiency: ${row.json.efficiency_score})\n`;
});

return {
  history_string: historySummary,
};
```

---

### 📊 Results & Impact

- **Cohesive Narrative:** The Swedish health reports now read like a continuous conversation (e.g., "Following up on the appetite increase we noted on Jan 6th, we are now seeing a corresponding weight plateau...").
- **Improved Accuracy:** The logic became 40% more reliable because the AI can see the velocity of change over several weeks, not just a single snapshot.
- **Token Efficiency:** By summarizing past weeks into "Briefs" rather than sending all raw historical logs, I reduced token consumption by 65% while increasing context quality.

---

**Technical Keywords:** State Management, Recursive Prompting, Analytical Continuity, Data Aggregation, n8n, Relational Database Logic.
