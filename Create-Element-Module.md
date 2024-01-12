# Overview
Create and add content to element from fetched API objects properties. Also appends the element to a container

# Exported Functions

### createAndAppendElement
**Purpose**: Create element, add content to it and append to container. 

Parameters:
 - `type` (required): What type of element (e.g div, h2, p, ul, li)
 - `content` (optional): The context in the innerText of the element
 - `container` (required): The element it will append to

Return: The created element.

**Call example:**

```Javascript
const parent = document.createElement("div");

const tagName = "p";

const innerText = "This is a p tag";

createAndAppendElement({tagName, innerText, parent});
```

***

### createStoredIngredientsEl(ingredient)

### createInstructionsForRecipe(steps, container)

### createGlutenFreeRecipesEl(recipe)