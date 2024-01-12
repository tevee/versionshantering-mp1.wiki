# Overview
Create and add content to element from fetched API objects properties. Also appends the element to a container

# Exported Functions

### createAndAppendElement
**Purpose**: Create element, add content to it and append to container. 

**Parameters**:
 - `type`: What type of element (e.g div, h2, p, ul, li)
 - `content` (optional): The context in the innerText of the element
 - `container`: The element it will append to

**Return**: The created element.

**Call example:**

```Javascript
const parent = document.createElement("div");

const tagName = "p";

const innerText = "This is a p tag";

createAndAppendElement(tagName, innerText, parent);
```

***

### createStoredIngredientsEl(ingredient)
**Purpose**: Create a container to append to another container with id `storedIngredientsContainer`. The container contains an element with ingredient as content and a button to remove the element. The button has a value of the ingredient. 

**Parameters**:
 - `ingredient`: An array with strings of ingredients

### createInstructionsForRecipe(steps, container)
**Purpose**: Create element with steps as innerText and append it to a container

**Parameters**:
 - `steps`: A string with instructions
 - `container`: An element that act as a container