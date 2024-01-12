# Overview
main.js is the main JavaScript file. All Event Listener is added with corresponding imported callbackFn as argument.

## Global declarations

**Variables:**
- const contentContainerEl = is the element with id contentContainer
- const ingredientsFormEl = is the element with id getIngredientsForm
- const searchRecipeFormEl = is the element with id searchRecipe
- const storedIngredientsContainerEl = is the element with id storedIngredientsContainer
- const themeModeEl = is the element with id themeMode

**Called functions**
- handleDarkMode.set();

## Imported functions

### From Module display.js

displayRecipe, displayError

### From Module fetchAPI.js

getRandomRecipes

### From Module tabs.js

handleTabClick

### From Module hamburger.js

showSidebar, hideSidebar

### From Module search.js

handleGetAndDisplayIngredients, handleRemoveDisplayedIngredients, handleGetRecipesByIngredients, handlePopUpInstructions

### From Module thememode.js

handleDarkMode

## Event Listener

###  Body Event Listener
document.querySelector(".hamburger").addEventListener("click", showSidebar);
document.querySelector(".close").addEventListener("click", hideSidebar);

**Purpose:** Go to hamburger.js module for more info.

document.querySelector("nav").addEventListener("click", handleTabClick);

**Purpose:** Go to tabs.js module for more info.

***

### ingredientsFormEl.addEventListener("submit", handleGetAndDisplayIngredients);

**Purpose:** Go to search.js module for more info.

***

### storedIngredientsContainerEl.addEventListener("click", handleRemoveDisplayedIngredients);

**Purpose:** Go to search.js module for more info.

***

### searchRecipeFormEl.addEventListener("submit", handleGetRecipesByIngredients);

**Purpose:** Go to search.js module for more info.

***

### contentContainerEl.addEventListener("click", handlePopUpInstructions);

**Purpose:** Go to search.js module for more info.

***

### themeModeEl.addEventListener("change", handleDarkMode.change);

**Purpose:** Go to thememode.js module for more info.

***