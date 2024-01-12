# Overview
Handles all search related Event Listener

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

### handleDarkMode(event)

**Purpose:** Change theme mode if checkbox is true or false. True sets background and text color to dark mode. False sets background and text color to white mode.

**Parameters:**
- (required): `{ event }` is the event of the Event Listener

***