# Overview
main.js is the main JavaScript file. All Event Listener is added with the callbackFn 

## Global variables
- const ingredientsFormEl: is the element with id getIngredientsForm
- const searchRecipeFormEl: is the element with id searchRecipe

## Imported functions

### From Module fetchAPI.js

getRecipesByIngredients, getInstructionsFromRecipeById

### From Module display.js

displaySearchedIngredients, removePrevIngredientSearch, displayError, removePrevRecipeSearch, displayRecipeByIngredients, displayInstructionsForRecipe


## Event Listener

### handleGetAndDisplayIngredients(event)

**Purpose:** Store the searched ingredient in array savedResults.ingredients and displays an element with the stored ingredient.

**Parameters:**
- (required): `{ event }` is the event of the Event Listener

***