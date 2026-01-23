Please architect the meal plan for the upcoming week based on the following data.

Follow the Architect system rules strictly.
Output JSON only.

### 1. DYNAMIC STRATEGY & QUOTAS
- **Strategy Mode:** {{ $('Calculations_Before_AI').item.json.determined_rules.strategy_mode }}
- **Innovation Quota:** {{ $('Calculations_Before_AI').item.json.determined_rules.quota_innovation }} (Includes Skeleton Rows as priority)
- **Library Quota:** {{ $('Calculations_Before_AI').item.json.determined_rules.quota_library }}

### 2. WEEKLY CALENDAR & TARGETS
Analyze each day carefully.

If `is_active = false`:
- Do NOT create a new meal
- Use the provided request or null structure

{{ $('Calculations_Before_AI').item.json.determined_rules.schedule.map(day => 
`---
**DATE:** ${day.date} (${day.day})
**STATUS:** ${day.is_active ? 'ACTIVE - Choose a meal' : 'RESTRICTED - See Request/Schedule'}
**TARGET:** ${day.target_batch_kcal} kcal | **PORTIONS:** ${day.portions_count}
**SCHEDULE CONTEXT:** ${day.schedule || 'No activities'}
**MANDATORY REQUEST:** ${day.meal_request || 'None'}`
).join('\n\n') }}

### 3. EXISTING DISHES LIBRARY (CSV)
{{ $('Calculations_Before_AI').item.json.determined_rules.existing_dishes_csv }}

### 4. APPROVED INGREDIENTS & RATINGS (CSV)
Refer to the System Strategy for interpreting the 'rating' column below.
{{ $json.architect_csv }}

### 5. ADDITIONAL CONTEXT
- **Family member Status:** {{ $('Calculations_Before_AI').item.json.determined_rules.insight_trigger }} regarding weight goal.
- **Picky eaters:** yes