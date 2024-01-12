# Overview
main.js is the main JavaScript file. All Event Listener is added with corresponding imported callbackFn as argument.

## Global variables
- const ingredientsFormEl: is the element with id getIngredientsForm
- const searchRecipeFormEl: is the element with id searchRecipe

## Imported functions

### From Module fetchAPI.js

getRecipesByIngredients, getInstructionsFromRecipeById

### From Module display.js

displaySearchedIngredients, removePrevIngredientSearch, displayError, removePrevRecipeSearch, displayRecipeByIngredients, displayInstructionsForRecipe

## Event Listener

### ingredientsFormEl.addEventListener("submit", handleGetAndDisplayIngredients);
### storedIngredientsContainerEl.addEventListener("click", handleRemoveDisplayedIngredients);
### searchRecipeFormEl.addEventListener("submit", handleGetRecipesByIngredients);
### contentContainerEl.addEventListener("click", handlePopUpInstructions);
### themeModeEl.addEventListener("change", handleDarkMode.change);

***