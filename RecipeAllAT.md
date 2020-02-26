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
| [recipe_OnePotPastamitSpinat](- "?=#result.recipeRefTwo")   | [One Pot Pasta mit Spinat](- "?=#result.titleTwo")  | [One Pot Pasta + Spinat = ein Essen für Feinschmecker: Wenn du für Spinat, Knoblauch und Nudeln brennst, wirst du dieses Gericht jeden Tag essen wollen! ](- "?=#result.descriptionTwo") | [Pasta](- "?=#result.tagTwoFirst") |[7](- "?=#result.countTwo") | [https://www.daskochrezept.de/rezepte/one-pot-pasta-mit-spinat](- "?=#result.sourceTwo")