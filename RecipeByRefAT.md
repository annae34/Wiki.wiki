# RecipeByRefAT

# RecipeByRefAT
#### GET
##### Summary:

returns recipe by its reference
#### [Example](- "getRecipeByRef")
[/api/recipes/](- "#api") with reference [recipe_OnePotPastamitWirsing](- "#ref") is calling an [Endpoint](- "#resultRef = getRecipeByRef(#api,#ref)") to get Recipe with specified ID from Database. The returned Recipe should contain the following Values:

| RecipeRef | Name | Short Description | Tags | Ingredient Count | link |
| ---| -----| ----------------- | ---- | ---------------- | -----|
|[recipe_OnePotPastamitWirsing](- "?=#resultRef.recipeRefOne")|[One Pot Pasta mit Wirsing](- "?=#resultRef.titleOne") |[One Pot Pasta mit Wirsing klingt erstmal nicht nach dem Lieblingsgericht der Kids – aber mit Leberkäse, bunten Nudeln und Emmentaler sieht die Welt doch schon gleich ganz anders aus oder?](- "?=#resultRef.descriptionOne") ||[9](- "?=#resultRef.countOne") |[https://www.daskochrezept.de/rezepte/one-pot-pasta-mit-wirsing](- "?=#resultRef.sourceOne")|

