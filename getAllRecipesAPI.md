# Kochspot API
API description in Markdown.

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

### Models


#### Recipe

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| id | string |  | No |
| name | string |  | No |
| tags | [ string ] |  | No |
| ingredientsCount | integer |  | No |
| shortDescription | string |  | No |
| instructions | string |  | No |

#### Recipes

| Name | Type | Description | Required |
| ---- | ---- | ----------- | -------- |
| Recipes | array |  |  |

### [Example - testfile](- "basic")

The full name [Jane Smith](- "#name") is [broken](- "#result = split(#name)") into first name [Jane](- "?=#result.firstName") and last name [Smith](- "?=#result.lastName").


### [Example](- "getRecipes")

Calling this [/api/recipes](- "#api") is calling a [function](- "#result = getRecipes(#api)") to get Data from Database. The api should return some recipes and contain Values like below:


| ID | Name | Short Description | Tags | Ingredient Count | link |
| ---| -----| ----------------- | ---- | ---------------- | -----| 
| [id](- "?=#result.id")   | [One Pot Pasta mit Kürbis](- "?=#result.name")  | [Sag Hallo zu deinem heutigen Mittagessen: One Pot Pasta mit Kürbis! Feine Penne mit Speck, Kürbis, Salbei und Olivenöl. Mehr Worte sind nicht nötig...](- "=?#result.description") | [Pasta](- "?=#result.tag[0]") [Tag2](- "?=#result.tag[1]") |[5](- "?=#result.count") | [https://www.daskochrezept.de/rezepte/one-pot-pasta-mit-kuerbis](- "?=#result.source")