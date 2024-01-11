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
Purpose: If a user types a ingredient that dosent match with the API respons, in other words, if the response results in an empty array a error message will be displayed. If no random recipes on "discover" page are found then a error message will ve displayed to the user. If there are any other mistakes a message will be displayed to the user. 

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
Purpose: Display instructions for recipe. The function Loops trough the different steps of recipe instructions collected from the API. Creates a DIV and append all created p-element to the DIV.
Also creates a button to the popUpDiv.

Parameters: (optional): recipeArr, container

Returns: none

function displayGlutenFreeRecipes(obj)
