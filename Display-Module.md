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

### function displayRandomRecipe
Purpose: Get information from the API and add it to function createAndAppendElement.

Parameters: (optional): data

Returns: 

### function displayRecipeByIngredients(data)
Purpose: Display the ingredients for various recipes by iterating through all the images and titles. Create headings with the inner text 'ingredients' for each recipe. Iterate through both user-typed ingredients and ingredients that haven't been searched by the user but are still included in the recipe.

Parameters: (optional): data

Returns: 

### function displayInstructionsForRecipe
Purpose: Display instructions for recipe. The function Loops trough the different steps of recipe instructions collected from the API. Creates a DIV and append all created p-element to the DIV.
Also creates a button to the popUpDiv.

Parameters: (optional): recipeArr, container

Returns: 

function displayGlutenFreeRecipes(obj)
