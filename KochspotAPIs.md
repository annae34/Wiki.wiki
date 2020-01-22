# Kochspot API
API description in Markdown.
The Crawler collects data from https://www.daskochrezept.de/rezepte.
To test the API, Data and crawler, the Crawler is just looking for recipes in category "One-Pot-Pasta".This makes it easier to test, since the amount of recipes and ingredients is manageable. 

## Version: 1.0.0

### /recipes

#### GET
##### Summary:

Returns all Recipes

##### Description:

response is including Title and short description. To get ingredients and Instructions there is an other API

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| count | query | to return  specified amount of recipes | No | integer |

##### Responses

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 200 | OK | [Recipes](#recipes) |

#### [Example](- "getRecipes")

[/api/recipes](- "#api") is calling a [function](- "#result = getRecipes(#api)") to get all Recipes from Database. The api should contain the following recipes:


| RecipeRef | Name | Short Description | Tags | Ingredient Count | link |
| ---| -----| ----------------- | ---- | ---------------- | -----| 
| [recipe_OnePotPastamitKürbis](- "?=#result.recipeRefOne")   | [One Pot Pasta mit Kürbis](- "?=#result.titleOne")  | [Sag Hallo zu deinem heutigen Mittagessen: One Pot Pasta mit Kürbis! Feine Penne mit Speck, Kürbis, Salbei und Olivenöl. Mehr Worte sind nicht nötig...](- "?=#result.descriptionOne") | [Pasta](- "?=#result.tagOneFirst") [Tag2](- "?=#result.tagOneSecond") |[12](- "?=#result.countOne") | [https://www.daskochrezept.de/rezepte/one-pot-pasta-mit-kuerbis](- "?=#result.sourceOne")
| [recipe_OnePotPastamitSpinat](- "?=#result.recipeRefTwo")   | [One Pot Pasta mit Spinat](- "?=#result.titleTwo")  | [One Pot Pasta + Spinat = ein Essen für Feinschmecker: Wenn du für Spinat, Knoblauch und Nudeln brennst, wirst du dieses Gericht jeden Tag essen wollen!](- "?=#result.descriptionTwo") | [Pasta](- "?=#result.tagTwoFirst") |[7](- "?=#result.countTwo") | [https://www.daskochrezept.de/rezepte/one-pot-pasta-mit-spinat](- "?=#result.sourceTwo")
### /recipes/{recipeRef}

#### GET
##### Summary:

returns recipe by id

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| recipeRef | path |  | Yes | string |

##### Responses

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 200 | ok | [Recipe](#recipe) |

### /ingredients

#### GET
##### Summary:

Returns all Recipes

##### Description:

response is including Title and short description. To get ingredients and Instructions there is an other API

##### Parameters

| Name | Located in | Description | Required | Schema |
| ---- | ---------- | ----------- | -------- | ---- |
| count | query | to return  specified amount of recipes | No | integer |

##### Responses

| Code | Description | Schema |
| ---- | ----------- | ------ |
| 200 | OK | [Ingredients](#ingredients) |

### Models


#### Recipe

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| id | string |  | No |
| title | string |  | No |
| tags | [ string ] |  | No |
| ingredientsCount | integer |  | No |
| shortDescription | string |  | No |

#### Recipes

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| Recipes | array |  |  |

#### RecipeRefs

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| recipeID | string |  | No |
| amount | number |  | No |

#### Ingredient

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| name | string |  | No |
| unit | string |  | No |
| recipeRefs | [ [RecipeRefs](#reciperefs) ] |  | No |

#### Ingredients

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| Ingredients | array |  |  |