# RecipeALLAT
### /recipes

#### GET
##### Summary:

Returns all Recipes

##### Description:

response is including recipe name, short description also called teaser, tags like vegetarian or italian, count of ingredients needed for that recipe, link to original page of recipe
#### [Example](- "getRecipes")

[/api/recipes/all](- "#api") is calling a [function](- "#result = getAllRecipes(#api)") to get all Recipes from Database. The api should contain the following recipes:


| RecipeRef | Name | Short Description | Tags | Ingredient Count | link |
| ---| -----| ----------------- | ---- | ---------------- | -----| 
| [recipe_OnePotPastamitKürbis](- "?=#result.recipeRefOne")   | [One Pot Pasta mit Kürbis](- "?=#result.titleOne")  | [Sag Hallo zu deinem heutigen Mittagessen: One Pot Pasta mit Kürbis! Feine Penne mit Speck, Kürbis, Salbei und Olivenöl. Mehr Worte sind nicht nötig...](- "?=#result.descriptionOne") | [Pasta](- "?=#result.tagOneFirst") [Tag2](- "?=#result.tagOneSecond") |[12](- "?=#result.countOne") | [https://www.daskochrezept.de/rezepte/one-pot-pasta-mit-kuerbis](- "?=#result.sourceOne")
| [recipe_OnePotPastamitParmesan](- "?=#result.recipeRefTwo")   | [One Pot Pasta mit Parmesan](- "?=#result.titleTwo")  | [Wir lieben Käse! Und ganz besonders diese One Pot Pasta mit Parmesan. Weil sie dank der Kombi aus Sahne und Käse so lecker cremig daherkommt. Ein wenig Zitrone bringt die nötige Leichtigkeit. ](- "?=#result.descriptionTwo") | [Pasta](- "?=#result.tagTwoFirst") |[10](- "?=#result.countTwo") | [https://www.daskochrezept.de/rezepte/one-pot-pasta-mit-parmesan](- "?=#result.sourceTwo")