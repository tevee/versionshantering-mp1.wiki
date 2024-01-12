# Overview
Handles all search related Event Listener

## Global variables
- const ingredientsFormEl: is the element with id getIngredientsForm
- const searchRecipeFormEl: is the element with id searchRecipe

**Objects:**
- savedResults - property: ingredients, value: array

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

**Purpose:** Store the searched ingredient in array savedResults.ingredients and displays an element with the stored ingredient.

**Parameters:**
- (required): `{ event }` is the event of the Event Listener

***

### handleRemoveDisplayedIngredients(event)

**Purpose:** Loops the array with stored ingredients, checks whether the value of the event target matches a stored ingredient, finds the index of the stored ingredients and removes it from the array. Also removes the displayed element with the stored ingredient.

**Parameters:**
- (required): `{ event }` is the event of the Event Listener

***

### handleGetRecipesByIngredients(event)

**Purpose:** Fetches all the stored ingredients and display recipes. Also updates the element that displays all stored ingredients.

**Parameters:**
- (required): `{ event }` is the event of the Event Listener

***

### handlePopUpInstructions(event)

**Purpose:** Display pop up container with instructions for corresponding recipe. Also removes the display upon clicking close.

**Parameters:**
- (required): `{ event }` is the event of the Event Listener

***