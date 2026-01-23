### MISSION
Transform the following Meal Blueprint into a complete, realistic Swedish recipe. Use the provided INGREDIENT DATABASE (CSV) to calculate exact amounts to hit the calorie target while maintaining culinary integrity.

### MEAL BLUEPRINT
- **Day:** {{ $('Switch').item.json.day }}
- **Meal Name:** {{ $('Switch').item.json.meal_name }}
- **Meal Type:** {{ $('Switch').item.json.recipe_meta.meal_type }}
- **Primary Protein:** {{ $('Switch').item.json.recipe_meta.primary_protein }}
- **Primary Starch:** {{ $('Switch').item.json.recipe_meta.primary_starch }}
- **Target Batch Calories:** {{ $('Switch').item.json.recipe_meta.target_batch_calories }} kcal
- **Portions:** {{ $('Switch').item.json.recipe_meta.portions }}
- **Macro Focus:** {{ $('Switch').item.json.recipe_meta.macro_focus }}
- **Prep Time:** {{ $('Switch').item.json.recipe_meta.prep_time }}
- **Cook Time** {{ $('Switch').item.json.recipe_meta.cook_time }}
- **Chef's Notes:** {{ $('Switch').item.json.chefInstructions }}

### MANDATORY STRATEGY RANGES (Per Portion):
- Protein: {{ $('Switch').item.json.mandatory_ranges.protein_per_port }}
- Starch: {{ $('Switch').item.json.mandatory_ranges.starch_per_port }}
- Vegetables: {{ $('Switch').item.json.mandatory_ranges.veg_per_port }}
- Note: {{ $('Switch').item.json.mandatory_ranges.chef_note }}

### INGREDIENT DATABASE & FAMILY RATINGS  (CSV)
{{ $('Set_Food_Reference_Json').first().json.chef_csv }}

### EXECUTION CONSTRAINTS
1. **Selection:** Choose ingredients from the INGREDIENT DATABASE (CSV) that match the "Meal Name" and "Type."
2. **Language:** Strictly Swedish for instructions and names.
3. **Realism:** Ensure the quantities are culinary realistic for {{ $('Switch').item.json.recipe_meta.portions }} portions.

Return the JSON object now.