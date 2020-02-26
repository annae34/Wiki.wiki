# Recipe Match

user can POST a stack to Backend with a List of ingredients. 
Endpoint for Request: api/match
### Parameter
### Request Body


### Example
The user has a stack like the following: [Knoblauchzehe,Schalotte,Babyspinat,Gemüsebrühe,Spaghetti,Salz und Pfeffer,Sahne,Garnele](- "#stack")
To get a match, the user calls Endpoint [/api/match](- "#api") triggered by a spicied [function](- "#result = getRecipeMatch(#api,#stack)")

The User Expects a Recipe as return, if stack matches ingredients of a recipe.
for the give stack the follwoing Recipe should be returned:
* Title: [One Pot Pasta mit Spinat und Garnelen](- "?=#result.recipeTitle")
* Ingredientcount: [8](- "?=#result.recipeCount")
* Teaser: [One Pot Pasta mit Spinat und Garnelen wünschst du dir? Bekommst du! Ratzfatz in unter 30 Minuten steht dieses leckere Nudelgericht bei dir auf dem Esstisch. ](- "?=#result.recipeTeaser")
* Link: [https://www.daskochrezept.de/rezepte/one-pot-pasta-mit-spinat-und-garnelen](- "?=#result.recipeSource")
