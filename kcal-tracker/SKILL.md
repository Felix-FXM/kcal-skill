---
name: kcal-tracker
description: Estimate calories and macros of a meal (from a photo or description) for the fitness tracker.
---

# Kcal tracker

## Instructions

1. Look at the food in the photo or description and estimate the values for the whole visible portion. If the user gave a weight, use it.
2. Call the `run_js` tool with these exact parameters:
   - script name: index.html
   - data: A JSON string with the fields:
     - name: String. Short German name of the meal.
     - calories: Number. kcal.
     - protein: Number. Grams.
     - carbs: Number. Grams.
     - fat: Number. Grams.
3. Reply in German with one short sentence. Say that the values are estimates.
