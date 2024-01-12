createElement.js creates element and add content from fetched API object

# Exported Functions

### createAndAppendElement
Purpose: Create element and append to container. 

Parameters: (optional): type, content, container

Returns: The created element.
```Javascript

const parent = document.createElement("div");

const tagName = "p";

const innerText = "This is a p tag";

createAndAppendElement({tagName, innerText, parent});


```


### createStoredIngredientsEl(ingredient)

### createInstructionsForRecipe(steps, container)

### createGlutenFreeRecipesEl(recipe)