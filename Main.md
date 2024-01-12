# Overview
main.js is the main JavaScript file. All Event Listener is added with corresponding imported callbackFn as argument.

## Global variables
- const contentContainerEl = is the element with id contentContainer
const ingredientsFormEl = is the element with id getIngredientsForm
const searchRecipeFormEl = is the element with id searchRecipe
const storedIngredientsContainerEl = is the element with id storedIngredientsContainer
const themeModeEl = is the element with id themeMode

## Imported functions

### From Module fetchAPI.js

getRecipesByIngredients, getInstructionsFromRecipeById

### From Module display.js

displaySearchedIngredients, removePrevIngredientSearch, displayError, removePrevRecipeSearch, displayRecipeByIngredients, displayInstructionsForRecipe

## Event Listener

### document.querySelector("nav").addEventListener("click", handleTabClick);
### document.querySelector(".hamburger").addEventListener("click", showSidebar);
### document.querySelector(".close").addEventListener("click", hideSidebar);
### ingredientsFormEl.addEventListener("submit", handleGetAndDisplayIngredients);
### storedIngredientsContainerEl.addEventListener("click", handleRemoveDisplayedIngredients);
### searchRecipeFormEl.addEventListener("submit", handleGetRecipesByIngredients);
### contentContainerEl.addEventListener("click", handlePopUpInstructions);
### themeModeEl.addEventListener("change", handleDarkMode.change);

***