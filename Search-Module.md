# Overview
Handles all search related Event Listener

## Global variables
- const ingredientsFormEl: is the element with id getIngredientsForm
- const searchRecipeFormEl: is the element with id searchRecipe

**Objects:**
- savedResults
-- property: ingredients, value: array

## Imported functions

### From Module fetchAPI.js

- getRecipesByIngredients
- getInstructionsFromRecipeById

### From Module display.js

- displaySearchedIngredients
- removePrevIngredientSearch
- displayError
- removePrevRecipeSearch
- displayRecipeByIngredients
- displayInstructionsForRecipe


## Exported functions

### handleGetAndDisplayIngredients(event)

**Purpose:** 

**Parameters:**
- (required): `{ event }` is the event of the Event Listener

***