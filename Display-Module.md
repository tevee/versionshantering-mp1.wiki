# Overview
Display and remove displayed stored ingredients, recipes, popup instructions and error messages. It create elements and display the result from the parameter.

## Imported functions

createStoredIngredientsEl, createAndAppendElement, createInstructionsForRecipe

## Exported function

### displaySearchedIngredients(savedResultObj)
Purpose: Create the same amount of elements stored in the array in property ingredients from object savedResultObj.

Parameters:
 - `savedResultObj` (optional): Object with property ingredients where ingredients is an array stored with strings from the user input

***

### removePrevRecipeSearch()
**Purpose**: Empty the innerHTML of element with id `contentContainer`

***

### removePrevIngredientSearch()
**Purpose**: Empty the innerHTML of element with id `storedIngredientsContainer`

***

### displayError(error)
**Purpose**: If a user enters an ingredient that doesn't match any results in the API response, it will respond with an empty array which will create an error message and display it to the user. Similarly, if no random recipes are found on the "discover" page, an error message will be shown to the user. For any other errors, a corresponding message will be displayed to inform the user.

Parameters:
 - `error` (optional): The throwed error from async fetch in Fetch API Module

Returns: none

***

### displayRecipe
**Purpose**: Displays random recipe (which are used on page "discover"). Iterates trough all the images and titles and appends to the gridsystem being used on first page "discover".

Parameters:
 - `data` (optional): The fetched object from API

Returns: none

***

### displayRecipeByIngredients(data)
**Purpose**: Display the ingredients for various recipes by iterating through all the images and titles. Create headings with the inner text 'ingredients' for each recipe. Iterate through both user-typed ingredients and ingredients that haven't been searched by the user but are still included in the recipe.

Parameters:
 - `data` (optional): The fetched object from API

Returns: none

***

### displayInstructionsForRecipe
**Purpose**: Display instructions for recipe. The function iterates trough the different steps of recipe instructions collected from the API. Creates a DIV and append all created p-element to the DIV. Also creates a button to the pop up window in recipe.

Parameters:
 - `recipeArr` (optional): The property value of the fetched object from API
 - `container` (optional): Element with class name `recipe-card` used for appending elements to it

Returns: none
