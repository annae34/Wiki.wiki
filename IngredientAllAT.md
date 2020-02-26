# IngredientAllAT
### /ingredients

#### GET
##### Summary:

Returns all Ingredients

##### Description:


#### [Example](- "getIngredients")

[/api/ingredients/all](- "#api") is calling a [Endpoint](- "#resultIng = getAllIngredients(#api)") to get all Ingredients from Database. The response should contain the following information:

| Name | unit | RecipeReferences (List of all recipe references with this ingredient) |
| ---| -------| -----------------------------------------------------------|
|[Tomate](- "?=#resultIng.nameOne")|[kg for now](- "?=#resultIng.unitOne")|[ recipe_OnePotPastamitBasilikum](- "?=#resultIng.recipeRefListOneFirst") , [recipe_OnePotPastamitTomateundBasilikum](- "?=#resultIng.recipeRefListOneSecond"), [recipe_OnePotPastaohneFleisch](- "?=#resultIng.recipeRefListOneThird"), [recipe_OnePotPastaBolognese](- "?=#resultIng.recipeRefListOneFourth")|
|[Paprikaschote](- "?=#resultIng.nameTwo")|[kg for now](- "?=#resultIng.unitTwo")| [ recipe_OnePotPastamitPaprika](- "?=#resultIng.recipeRefListTwoFirst")| 
