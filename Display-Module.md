display.js includes: error message, remove displayed elements and loop arrays to create corresponding elements

# Imported functions

createStoredIngredientsEl
createAndAppendElement
 createInstructionsForRecipe
createGlutenFreeRecipesEl

# Exported function

### function displaySearchedIngredients(savedResultObj)

### function removePrevRecipeSearch()

### function removePrevIngredientSearch()

### function displayError(error)
Purpose: If a user enters an ingredient that doesn't match any results in the API response, it will respond with an empty array which will create an error message and display it to the user. Similarly, if no random recipes are found on the "discover" page, an error message will be shown to the user. For any other errors, a corresponding message will be displayed to inform the user.

Parameters: (optional): error

Returns: none

### function displayRecipe
Purpose: Displays random recipe (which are used on page "discover"). Iterates trough all the images and titles and appends to the gridsystem being used on first page "discover".

Parameters: (optional): data

Returns: none

### function displayRecipeByIngredients(data)
Purpose: Display the ingredients for various recipes by iterating through all the images and titles. Create headings with the inner text 'ingredients' for each recipe. Iterate through both user-typed ingredients and ingredients that haven't been searched by the user but are still included in the recipe.

Parameters: (optional): data

Returns: none

### function displayInstructionsForRecipe
Purpose: Display instructions for recipe. The function iterates trough the different steps of recipe instructions collected from the API. Creates a DIV and append all created p-element to the DIV.
Also creates a button to the pop up window in recipe.

Parameters: (optional): recipeArr, container

Returns: none

function displayGlutenFreeRecipes(obj)
