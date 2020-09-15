# IngredientByNameAT

### /ingredients/{name}

#### GET
##### Description:

Returns ingredient by its name.

#### [Example](- "getIngredientByName")
The User has Stack of Ingredients. To get Information for one of these ingredients, there should be a button.
Imagine a stack like: Tomate, Gorgonzola, Tagliatelle

To get all information for *Tomate*,  the button is calling [/api/ingredients/](- "#api")[Tomate](- "#ingOne")
The called [Function](- "#resultIngName = getIngredientByNameOne(#api,#ingOne)") should return these information:
* Name: [Tomate](- "?=#resultIngName.name")
* Unit: [kg for now](- "?=#resultIngName.unit")
* Recipe References: [recipe_OnePotPastamitBasilikum](- "?=#resultIngName.firstRef"), [recipe_OnePotPastaohneFleisch](- "?=#resultIngName.secondRef"), [recipe_OnePotPastamitTomateundBasilikum](- "?=#resultIngName.thirdRef"), [recipe_OnePotPastaBolognese](- "?=#resultIngName.fourthRef")

To get all information for *Gorgonzola* the button is calling [/api/ingredients/](- "#api")[Gorgonzola](- "#ingTwo")
The called [Function](- "#resultIngName = getIngredientByNameTwo(#api,#ingTwo)") should return these information:
* Name: [Gorgonzola](- "?=#resultIngName.name")
* Unit: [kg for now](- "?=#resultIngName.unit")
* Recipe References: [recipe_OnePotPastamitGorgonzola](- "?=#resultIngName.firstRef")

To get all information for *Tagliatelle* the button is calling [/api/ingredients/](- "#api")[Tagliatelle](- "#ingThree")
The called [Function](- "#resultIngName = getIngredientByNameThree(#api,#ingThree)") should return these information:
* Name: [Tagliatelle](- "?=#resultIngName.name")
* Unit: [kg for now](- "?=#resultIngName.unit")
* Recipe References: [recipe_OnePotPastamitGorgonzola](- "?=#resultIngName.firstRef"), [recipe_OnePotPastamitMilch](- "?=#resultIngName.secondRef")