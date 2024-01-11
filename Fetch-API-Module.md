# Overview
The Fetch API Module handles communication with the [Spoonacular API](https://spoonacular.com/food-api).


## Exported Functions


### getRandomRecipes(filters)

**Purpose**: Get random recipes based on provided filters.

**Parameters**:
- `filters` (optional): An object containing filters for the API request.
  - Valid keys: `includeTags`, `excludeTags`, `number`.

**Returns**: Promise of the fetched recipes.

***

### getRecipesByIngredients(filters)

**Purpose**: Get recipes based on provided ingredients.

**Parameters**:
- `filters`(required): An object containing filters for the API request. Must include "ingredients".
  - Valid keys: `ingredients`, `number`, `limitLicense`, `ranking`, `ignorePantry`

**Returns**: Promise of the fetched recipes.

***
### getRecipesByIngredientsExtended(filters)

**Purpose**: Get random recipes with extended information based on filters.

**Parameters**:
- `filters` (optional): An object containing filters for the API request.
  - Valid keys: `includeTags`, `excludeTags`, `number`.

**Returns**: Promise of the fetched recipes.

***

### getRecipesInformation(ids)

**Purpose**: Get additional information on recipes.

**Parameters**:
- `ids` (required): An array containing recipe ids.

**Returns**: Promise of the fetched recipes.

***

### getInstructionsFromRecipeById(id)

 **Purpose**: Get instructions for recipe by id.

**Parameters**: 
- `id` (required): Id of a recipe.

**Returns**: Promise of the instructions of a recipe.

***

### getRecipesWithComplexSearch(filters)

**Purpose**: Search for recipes with complex search.

**Parameters**: 
- `filters` (optional): An object containing filters for the API request. Key `query` is required.
  - Valid keys: `query`, `cuisine`, e.g. Refer to API documentation for the comprehensive list.

**Returns**: Promise of recipes that match the filters.


## API Communication

All API requests are routed through `fetchData()`.


### fetchData(url)

**Purpose**: Fetch and return data from URL.

**Parameters**:
- `url` (required): Full request URL.

**Returns**: Promise of data.


## Helper Functions


### generateURL(endpoint, filters)

**Purpose**: Generate URL for the spoonacular API.

**Parameters**:
- `filters` (optional): An object containing filters for the API request.
- `endpoint` (required): A string with the desired endpoint.

**Returns**: Full URL.

***

### getFilterString(filters)

**Purpose**: Create API readable query string.

**Parameters**:
- `filters` (optional): An object containing filters for the API request.

**Returns**: Query string.

***

### convertCamelToKebab(string)

**Purpose**: Turn camel case string to kebab case.

**Parameters**:
- `string` (required): String to be transformed.

**Returns**: Transformed string.
