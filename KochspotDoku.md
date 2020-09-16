# Get all default ingredients

returns Default Ingredients List.

## Request:

``` http
GET /api/defaultingredients/all HTTP/1.1
Host: localhost:8080
```

## Request Body:

``` 
```

## Request response body:

    [{"id":"5f60dbfab0467478b47a74f4","name":"Frühlingszwiebel","unit":"count","aliases":["Schlotte","Zwiebelpiepe"]},{"id":"5f60f62e63deac26cd559700","name":"Lauch","unit":"count","aliases":["porre"]}]

# Post default Ingredient

Save new Default Ingredient

## Request:

``` http
POST /api/defaultingredient HTTP/1.1
Content-Type: application/json;charset=UTF-8
Host: localhost:8080
Content-Length: 91

{"id":null,"name":"Frühlingszwiebel","unit":"count","aliases":["Schlotte","Zwiebelpiepe"]}
```

## Request Body:

    {"id":null,"name":"Frühlingszwiebel","unit":"count","aliases":["Schlotte","Zwiebelpiepe"]}

## Request response body:

    {"id":"5f625a617dc6ef2f2bb0f9de","name":"Frühlingszwiebel","unit":"count","aliases":["Schlotte","Zwiebelpiepe"]}

# Get Book Recipe Matches

Returns recipes in case of 100% ingredient match

## Request:

``` http
POST /api/matchIng HTTP/1.1
Content-Type: application/json;charset=UTF-8
Host: localhost:8080
Content-Length: 107

["Knoblauchzehe","Schalotte","Babyspinat","Gemüsebrühe","Spaghetti","Salz und Pfeffer","Sahne","Garnele"]
```

## Request Body:

    ["Knoblauchzehe","Schalotte","Babyspinat","Gemüsebrühe","Spaghetti","Salz und Pfeffer","Sahne","Garnele"]

## Request response body:

    [{"id":"5f625a627dc6ef2f2bb0f9e1","recipeRef":"recipe_testRecipe","title":"test Recipe","ingredientCount":5,"recipeTeaser":"Rezept zum Testen des Endpoints","tags":null,"source":"no link at all","ingredients":["Knoblauchzehe","Schalotte","Babyspinat","Gemüsebrühe","Spaghetti","Salz und Pfeffer","Sahne","Garnele"]}]

## Recipe Match - Ingredient in stack Not Found

    ["Knoblauchzehhhe","Schalotte","Babyspinat","Gemüsebrühe","Spaghetti","Salz und Pfeffer","Sahne","Garnele"]

``` http
HTTP/1.1 204 No Content
Vary: Origin
Vary: Access-Control-Request-Method
Vary: Access-Control-Request-Headers
```

## Recipe Match - No matches found: No Content

    ["Knoblauchzehe","Schalotte"]

``` http
HTTP/1.1 204 No Content
Vary: Origin
Vary: Access-Control-Request-Method
Vary: Access-Control-Request-Headers
```

## Recipe Match: error in stack

    "[[Knoblauchzehe, Schalotte]]"

``` http
HTTP/1.1 400 Bad Request
Vary: Origin
Vary: Access-Control-Request-Method
Vary: Access-Control-Request-Headers
```

# Get Ingredient By Name

There are some Datasets on MongoDB Collection. Test snippet
**get-by-name-mongo** shows one of these datasets. Whereas test snippet
**get-by-name** shows a new generated dataset

## Request Parameters

| Parameter | Description                                          |
| --------- | ---------------------------------------------------- |
| `name`    | TEst AEI 160320 The name of the requested ingredient |

/api/ingredients/{name}

## Response Fields:

| Path               | Type     | Description                                                                                                                                                                                                            |
| ------------------ | -------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `name`             | `String` | AEI test 16032020 name of ingredient                                                                                                                                                                                   |
| `unit`             | `String` | unit is not set yet. There shoul be a standard unit depending on ingredient                                                                                                                                            |
| `reciperefs`       | `Array`  | a list of all recipes cooked with that ingredient                                                                                                                                                                      |
| `refs[].recipeRef` | `String` | not set yet. there is an error with scrapy and embedded documents. so embedded Document are replaced with a string list of recipes for now. Note: There are no errors with manually added ingredients within this test |
| `refs[].amount`    | `Number` | not set yet, see description reciperef                                                                                                                                                                                 |
| `refs[].source`    | `Null`   | not set yet, see description reciperef                                                                                                                                                                                 |

## Request of Mongo Dataset:

``` http
GET /api/ingredients/Tomate HTTP/1.1
Host: localhost:8080
```

## Response Body of Mongo Dataset

the response of this dataset contains an array "recipeRef" which is not
set yet - see description in Response Field.

    {"id":"5e6e5df7774e1bb9ab395269","name":"Tomate","unit":"kg for now","reciperefs":["recipe_OnePotPastamitBasilikum","recipe_OnePotPastaohneFleisch","recipe_OnePotPastamitTomateundBasilikum","recipe_OnePotPastaBolognese"],"refs":[{"recipeRef":"not available yet","amount":0.0,"source":"not available yet"}]}

## Request of new generated dataset:

``` http
GET /api/ingredients/Gurke HTTP/1.1
Host: localhost:8080
```

## Request Response Body of new generated dataset:

    {"id":"5f625a617dc6ef2f2bb0f9dd","name":"Gurke","unit":"count","reciperefs":["ref_gurkensalat","ref_bunterSalat"],"refs":[{"recipeRef":"ref_Gurkensalat","amount":1.0,"source":null},{"recipeRef":"ref_bunterSalat","amount":0.5,"source":null}]}

## Ingredient Not Found

``` http
HTTP/1.1 404 Not Found
Vary: Origin
Vary: Access-Control-Request-Method
Vary: Access-Control-Request-Headers
```

# Get all ingredients

Returns a List of all Ingredients in mongo collection:

## Request:

``` http
GET /api/ingredients/all HTTP/1.1
Host: localhost:8080
```

## Request Response Body

    [{"id":"5e6e5df5774e1bb9ab3950ef","name":"Zwiebel","unit":"kg for now","reciperefs":["recipe_OnePotPastaohneFleisch","recipe_OnePotPastamitTomateundBasilikum","recipe_OnePotPastaBolognese","recipe_OnePotPastamitgetrocknetenTomaten"],"refs":[{"recipeRef":"not available yet","amount":0.0,"source":"not available yet"}]},{"id":"5e6e5df6774e1bb9ab39510d","name":"Möhre","unit":"kg for now","reciperefs":["recipe_OnePotPastaohneFleisch","recipe_AsiatischeOnePotPasta","recipe_OnePotPastaBolognese"],"refs":[{"recipeRef":"not available yet","amount":0.0,"source":"not available yet"}]},{"id":"5e6e5df6774e1bb9ab395118","name":"Riesengarnele","unit":"kg for now","reciperefs":["recipe_ThaiOnePotPasta"],"refs":[{"recipeRef":"not available yet","amount":0.0,"source":"not available yet"}]},{"id":"5e6e5df6774e1bb9ab395125","name":"Leberkäse","unit":"kg for now","reciperefs":["recipe_OnePotPastamitWirsing"],"refs":[{"recipeRef":"not available yet","amount":0.0,"source":"not available yet"}]},{"id":"5e6e5df6774e1bb9ab395131","name":"Knoblauchzehe","unit":"kg for now","reciperefs":["recipe_OnePotPastamitParmesan","recipe_OnePotPastamitGorgonzola","recipe_OnePotPastamitTKSpinat","recipe_OnePotPastamitSpinatundGarnelen","recipe_OnePotPastamitTomateundBasilikum","recipe_OnePotPastamitLachsundBrokkoli","recipe_OnePotPastaohneFleisch","recipe_ThaiOnePotPasta","recipe_VeganeOnePotPastamitSpinat","recipe_OnePotPastamitKürbis","recipe_OnePotPastamitBasilikum","recipe_OnePotPastaBolognese","recipe_AsiatischeOnePotPasta","recipe_KalorienarmeOnePotPasta"],"refs":[{"recipeRef":"not available yet","amount":0.0,"source":"not available yet"}]},{"id":"5e6e5df6774e1bb9ab395144","name":"Schalotte","unit":"kg for now","reciperefs":["recipe_OnePotPastamitSpinatundGarnelen","recipe_OnePotPastamitWirsing","recipe_OnePotPastamitKürbis"],"refs":[{"recipeRef":"not available yet","amount":0.0,"source":"not available yet"}]},{"id":"5e6e5df6774e1bb9ab39515b","name":"Petersilienzweig","unit":"kg for now","reciperefs":["recipe_OnePotPastamitBrokkoli"],"refs":[{"recipeRef":"not available yet","amount":0.0,"source":"not available yet"}]},{"id":"5e6e5df6774e1bb9ab395187","name":"Hokkaidokürbis","unit":"kg for now","reciperefs":["recipe_OnePotPastamitKürbis"],"refs":[{"recipeRef":"not available yet","amount":0.0,"source":"not available yet"}]},{"id":"5e6e5df6774e1bb9ab39519e","name":"Brokkoliröschen","unit":"kg for now","reciperefs":["recipe_OnePotPastamitLachsundBrokkoli","recipe_OnePotPastamitMilch","recipe_OnePotPastamitBrokkoli"],"refs":[{"recipeRef":"not available yet","amount":0.0,"source":"not available yet"}]},{"id":"5e6e5df6774e1bb9ab3951aa","name":"Knollensellerie","unit":"kg for now","reciperefs":["recipe_OnePotPastaohneFleisch","recipe_OnePotPastaBolognese"],"refs":[{"recipeRef":"not available yet","amount":0.0,"source":"not available yet"}]},{"id":"5e6e5df6774e1bb9ab3951b5","name":"Chilischote","unit":"kg for now","reciperefs":["recipe_ThaiOnePotPasta","recipe_AsiatischeOnePotPasta"],"refs":[{"recipeRef":"not available yet","amount":0.0,"source":"not available yet"}]},{"id":"5e6e5df6774e1bb9ab3951cd","name":"Gemüsebrühe","unit":"kg for now","reciperefs":["recipe_OnePotPastamitParmesan","recipe_OnePotPastamitSpinatundGarnelen","recipe_OnePotPastamitPaprika","recipe_OnePotPastamitGorgonzola","recipe_OnePotPastamitgetrocknetenTomaten","recipe_OnePotPastaohneFleisch","recipe_OnePotPastamitBrokkoli","recipe_OnePotPastamitKürbis","recipe_OnePotPastamitTomateundBasilikum","recipe_OnePotPastamitZitrone","recipe_AsiatischeOnePotPasta"],"refs":[{"recipeRef":"not available yet","amount":0.0,"source":"not available yet"}]},{"id":"5e6e5df6774e1bb9ab3951e6","name":"Spinat","unit":"kg for now","reciperefs":["recipe_OnePotPastamitGorgonzola","recipe_OnePotPastamitTKSpinat"],"refs":[{"recipeRef":"not available yet","amount":0.0,"source":"not available yet"}]},{"id":"5e6e5df6774e1bb9ab3951f3","name":"Basilikumzweig","unit":"kg for now","reciperefs":["recipe_OnePotPastamitBrokkoli","recipe_OnePotPastaohneFleisch"],"refs":[{"recipeRef":"not available yet","amount":0.0,"source":"not available yet"}]},{"id":"5e6e5df6774e1bb9ab395214","name":"Fleischbrühe","unit":"kg for now","reciperefs":["recipe_OnePotPastamitTKSpinat","recipe_OnePotPastaBolognese"],"refs":[{"recipeRef":"not available yet","amount":0.0,"source":"not available yet"}]},{"id":"5e6e5df7774e1bb9ab39525d","name":"Paprikaschote","unit":"kg for now","reciperefs":["recipe_OnePotPastamitPaprika","recipe_AsiatischeOnePotPasta"],"refs":[{"recipeRef":"not available yet","amount":0.0,"source":"not available yet"}]},{"id":"5e6e5df7774e1bb9ab395269","name":"Tomate","unit":"kg for now","reciperefs":["recipe_OnePotPastamitBasilikum","recipe_OnePotPastaohneFleisch","recipe_OnePotPastamitTomateundBasilikum","recipe_OnePotPastaBolognese"],"refs":[{"recipeRef":"not available yet","amount":0.0,"source":"not available yet"}]},{"id":"5e6e5df7774e1bb9ab395275","name":"Wirsing","unit":"kg for now","reciperefs":["recipe_OnePotPastamitWirsing"],"refs":[{"recipeRef":"not available yet","amount":0.0,"source":"not available yet"}]},{"id":"5e6e5df7774e1bb9ab395280","name":"Sahne","unit":"kg for now","reciperefs":["recipe_OnePotPastamitParmesan","recipe_OnePotPastamitSpinatundGarnelen","recipe_OnePotPastamitGorgonzola"],"refs":[{"recipeRef":"not available yet","amount":0.0,"source":"not available yet"}]},{"id":"5e6e5df7774e1bb9ab39529a","name":"Gorgonzola","unit":"kg for now","reciperefs":["recipe_OnePotPastamitGorgonzola"],"refs":[{"recipeRef":"not available yet","amount":0.0,"source":"not available yet"}]},{"id":"5e6e5df7774e1bb9ab3952b0","name":"Basilikum","unit":"kg for now","reciperefs":["recipe_OnePotPastamitTomateundBasilikum","recipe_OnePotPastamitBasilikum","recipe_OnePotPastamitPaprika","recipe_OnePotPastaBolognese"],"refs":[{"recipeRef":"not available yet","amount":0.0,"source":"not available yet"}]},{"id":"5e6e5df7774e1bb9ab3952bb","name":"getrocknete Tomate","unit":"kg for now","reciperefs":["recipe_OnePotPastamitgetrocknetenTomaten"],"refs":[{"recipeRef":"not available yet","amount":0.0,"source":"not available yet"}]},{"id":"5e6e5df7774e1bb9ab3952c6","name":"Grüner Spargel","unit":"kg for now","reciperefs":["recipe_OnePotPastamitZitrone"],"refs":[{"recipeRef":"not available yet","amount":0.0,"source":"not available yet"}]},{"id":"5e6e5df7774e1bb9ab3952fb","name":"Mascarpone","unit":"kg for now","reciperefs":["recipe_OnePotPastamitLachsundBrokkoli","recipe_OnePotPastamitTKSpinat"],"refs":[{"recipeRef":"not available yet","amount":0.0,"source":"not available yet"}]},{"id":"5e6e5df7774e1bb9ab395310","name":"Erdnusskerne","unit":"kg for now","reciperefs":["recipe_ThaiOnePotPasta","recipe_AsiatischeOnePotPasta"],"refs":[{"recipeRef":"not available yet","amount":0.0,"source":"not available yet"}]},{"id":"5e6e5df7774e1bb9ab39531d","name":"Babyspinat","unit":"kg for now","reciperefs":["recipe_VeganeOnePotPastamitSpinat","recipe_OnePotPastamitSpinatundGarnelen"],"refs":[{"recipeRef":"not available yet","amount":0.0,"source":"not available yet"}]},{"id":"5e6e5df7774e1bb9ab395328","name":"Lachsfilet","unit":"kg for now","reciperefs":["recipe_OnePotPastamitMilch","recipe_OnePotPastamitLachsundBrokkoli"],"refs":[{"recipeRef":"not available yet","amount":0.0,"source":"not available yet"}]},{"id":"5e6e5df7774e1bb9ab395337","name":"Fusilli","unit":"kg for now","reciperefs":["recipe_OnePotPastamitPaprika"],"refs":[{"recipeRef":"not available yet","amount":0.0,"source":"not available yet"}]},{"id":"5e6e5df7774e1bb9ab39534e","name":"Spiralnudel","unit":"kg for now","reciperefs":["recipe_OnePotPastamitWirsing"],"refs":[{"recipeRef":"not available yet","amount":0.0,"source":"not available yet"}]},{"id":"5e6e5df7774e1bb9ab395359","name":"Bandnudeln","unit":"kg for now","reciperefs":["recipe_OnePotPastamitParmesan","recipe_OnePotPastamitZitrone","recipe_OnePotPastamitLachsundBrokkoli"],"refs":[{"recipeRef":"not available yet","amount":0.0,"source":"not available yet"}]},{"id":"5e6e5df7774e1bb9ab395370","name":"Tagliatelle","unit":"kg for now dsfsdfsdfsdf","reciperefs":["recipe_OnePotPastamitGorgonzola","recipe_OnePotPastamitMilch"],"refs":[{"recipeRef":"not available yet","amount":0.0,"source":"not available yet"}]},{"id":"5e6e5df8774e1bb9ab39537b","name":"Erbse","unit":"kg for now","reciperefs":["recipe_OnePotPastamitBrokkoli"],"refs":[{"recipeRef":"not available yet","amount":0.0,"source":"not available yet"}]},{"id":"5e6e5df8774e1bb9ab3953a2","name":"Bio-Zitrone","unit":"kg for now","reciperefs":["recipe_OnePotPastamitZitrone","recipe_OnePotPastamitParmesan"],"refs":[{"recipeRef":"not available yet","amount":0.0,"source":"not available yet"}]},{"id":"5e6e5df8774e1bb9ab3953ae","name":"Salbeizweig","unit":"kg for now","reciperefs":["recipe_OnePotPastamitKürbis"],"refs":[{"recipeRef":"not available yet","amount":0.0,"source":"not available yet"}]},{"id":"5e6e5df8774e1bb9ab3953e4","name":"Penne","unit":"kg for now","reciperefs":["recipe_OnePotPastamitTKSpinat","recipe_OnePotPastaohneFleisch","recipe_OnePotPastamitBrokkoli","recipe_OnePotPastamitgetrocknetenTomaten","recipe_OnePotPastamitKürbis"],"refs":[{"recipeRef":"not available yet","amount":0.0,"source":"not available yet"}]},{"id":"5e6e5df8774e1bb9ab3953ee","name":"Weißwein","unit":"kg for now","reciperefs":["recipe_OnePotPastamitLachsundBrokkoli","recipe_OnePotPastamitgetrocknetenTomaten","recipe_OnePotPastamitZitrone"],"refs":[{"recipeRef":"not available yet","amount":0.0,"source":"not available yet"}]},{"id":"5e6e5df8774e1bb9ab3953f8","name":"Olivenöl","unit":"kg for now","reciperefs":["recipe_OnePotPastaohneFleisch","recipe_OnePotPastamitgetrocknetenTomaten","recipe_OnePotPastamitBasilikum","recipe_OnePotPastamitTomateundBasilikum","recipe_OnePotPastamitKürbis","recipe_OnePotPastamitPaprika"],"refs":[{"recipeRef":"not available yet","amount":0.0,"source":"not available yet"}]},{"id":"5e6e5df8774e1bb9ab395405","name":"Kokosöl","unit":"kg for now","reciperefs":["recipe_ThaiOnePotPasta"],"refs":[{"recipeRef":"not available yet","amount":0.0,"source":"not available yet"}]},{"id":"5e6e5df8774e1bb9ab39540f","name":"Spaghetti aus Hartweizengrieß","unit":"kg for now","reciperefs":["recipe_VeganeOnePotPastamitSpinat"],"refs":[{"recipeRef":"not available yet","amount":0.0,"source":"not available yet"}]},{"id":"5e6e5df8774e1bb9ab395419","name":"Kaper","unit":"kg for now","reciperefs":["recipe_OnePotPastamitMilch"],"refs":[{"recipeRef":"not available yet","amount":0.0,"source":"not available yet"}]},{"id":"5e6e5df8774e1bb9ab395425","name":"Orange","unit":"kg for now","reciperefs":["recipe_OnePotPastamitPaprika"],"refs":[{"recipeRef":"not available yet","amount":0.0,"source":"not available yet"}]},{"id":"5e6e5df8774e1bb9ab395431","name":"Spaghetti","unit":"kg for now","reciperefs":["recipe_OnePotPastamitBasilikum","recipe_OnePotPastamitSpinatundGarnelen","recipe_OnePotPastamitTomateundBasilikum","recipe_KalorienarmeOnePotPasta"],"refs":[{"recipeRef":"not available yet","amount":0.0,"source":"not available yet"}]},{"id":"5e6e5df8774e1bb9ab395441","name":"Butter","unit":"kg for now","reciperefs":["recipe_OnePotPastamitWirsing"],"refs":[{"recipeRef":"not available yet","amount":0.0,"source":"not available yet"}]},{"id":"5e6e5df8774e1bb9ab395455","name":"Parmesan","unit":"kg for now","reciperefs":["recipe_OnePotPastamitParmesan","recipe_OnePotPastamitTKSpinat","recipe_OnePotPastamitBrokkoli","recipe_OnePotPastamitPaprika","recipe_OnePotPastamitZitrone","recipe_OnePotPastamitKürbis","recipe_OnePotPastaohneFleisch"],"refs":[{"recipeRef":"not available yet","amount":0.0,"source":"not available yet"}]},{"id":"5e6e5df8774e1bb9ab395481","name":"Champignon","unit":"kg for now","reciperefs":["recipe_OnePotPastamitBrokkoli"],"refs":[{"recipeRef":"not available yet","amount":0.0,"source":"not available yet"}]},{"id":"5e6e5df8774e1bb9ab395493","name":"Tomatenmark","unit":"kg for now","reciperefs":["recipe_OnePotPastamitTomateundBasilikum","recipe_OnePotPastaohneFleisch","recipe_OnePotPastaBolognese"],"refs":[{"recipeRef":"not available yet","amount":0.0,"source":"not available yet"}]},{"id":"5e6e5df8774e1bb9ab3954a9","name":"Kräuter der Saison","unit":"kg for now","reciperefs":["recipe_OnePotPastamitZitrone"],"refs":[{"recipeRef":"not available yet","amount":0.0,"source":"not available yet"}]},{"id":"5e6e5df8774e1bb9ab3954b3","name":"Speckstreifen","unit":"kg for now","reciperefs":["recipe_OnePotPastamitKürbis"],"refs":[{"recipeRef":"not available yet","amount":0.0,"source":"not available yet"}]},{"id":"5e6e5df8774e1bb9ab3954cd","name":"Ingwer","unit":"kg for now","reciperefs":["recipe_AsiatischeOnePotPasta"],"refs":[{"recipeRef":"not available yet","amount":0.0,"source":"not available yet"}]},{"id":"5e6e5df8774e1bb9ab3954d7","name":"Kirschtomate","unit":"kg for now","reciperefs":["recipe_KalorienarmeOnePotPasta"],"refs":[{"recipeRef":"not available yet","amount":0.0,"source":"not available yet"}]},{"id":"5e6e5df9774e1bb9ab3954ee","name":"Zitrone","unit":"kg for now","reciperefs":["recipe_OnePotPastamitLachsundBrokkoli"],"refs":[{"recipeRef":"not available yet","amount":0.0,"source":"not available yet"}]},{"id":"5e6e5df9774e1bb9ab395504","name":"Currypaste","unit":"kg for now","reciperefs":["recipe_ThaiOnePotPasta","recipe_AsiatischeOnePotPasta"],"refs":[{"recipeRef":"not available yet","amount":0.0,"source":"not available yet"}]},{"id":"5e6e5df9774e1bb9ab395510","name":"Rapsöl","unit":"kg for now","reciperefs":["recipe_VeganeOnePotPastamitSpinat"],"refs":[{"recipeRef":"not available yet","amount":0.0,"source":"not available yet"}]},{"id":"5e6e5df9774e1bb9ab39551f","name":"Milch","unit":"kg for now","reciperefs":["recipe_OnePotPastamitMilch"],"refs":[{"recipeRef":"not available yet","amount":0.0,"source":"not available yet"}]},{"id":"5e6e5df9774e1bb9ab395540","name":"Salz und Pfeffer","unit":"kg for now","reciperefs":["recipe_OnePotPastamitWirsing","recipe_OnePotPastamitSpinatundGarnelen","recipe_OnePotPastamitTKSpinat","recipe_OnePotPastamitLachsundBrokkoli","recipe_KalorienarmeOnePotPasta","recipe_OnePotPastamitBasilikum","recipe_OnePotPastamitGorgonzola","recipe_OnePotPastamitKürbis","recipe_OnePotPastamitBrokkoli","recipe_OnePotPastamitgetrocknetenTomaten","recipe_OnePotPastamitMilch","recipe_OnePotPastamitPaprika","recipe_OnePotPastamitTomateundBasilikum","recipe_OnePotPastamitZitrone","recipe_OnePotPastaBolognese"],"refs":[{"recipeRef":"not available yet","amount":0.0,"source":"not available yet"}]},{"id":"5e6e5df9774e1bb9ab395550","name":"Salz","unit":"kg for now","reciperefs":["recipe_OnePotPastamitParmesan","recipe_VeganeOnePotPastamitSpinat","recipe_OnePotPastaohneFleisch"],"refs":[{"recipeRef":"not available yet","amount":0.0,"source":"not available yet"}]},{"id":"5e6e5df9774e1bb9ab39556e","name":"Pflanzenöl","unit":"kg for now","reciperefs":["recipe_OnePotPastamitBrokkoli","recipe_OnePotPastaBolognese"],"refs":[{"recipeRef":"not available yet","amount":0.0,"source":"not available yet"}]},{"id":"5e6e5df9774e1bb9ab395593","name":"Zitronenöl","unit":"kg for now","reciperefs":["recipe_OnePotPastamitZitrone"],"refs":[{"recipeRef":"not available yet","amount":0.0,"source":"not available yet"}]},{"id":"5e6e5df9774e1bb9ab3955c1","name":"Tomatensaft","unit":"kg for now","reciperefs":["recipe_KalorienarmeOnePotPasta"],"refs":[{"recipeRef":"not available yet","amount":0.0,"source":"not available yet"}]},{"id":"5e6e5df9774e1bb9ab3955f2","name":"Kokosmilch","unit":"kg for now","reciperefs":["recipe_ThaiOnePotPasta","recipe_AsiatischeOnePotPasta"],"refs":[{"recipeRef":"not available yet","amount":0.0,"source":"not available yet"}]},{"id":"5e6e5df9774e1bb9ab395607","name":"Senf","unit":"kg for now","reciperefs":["recipe_OnePotPastamitMilch"],"refs":[{"recipeRef":"not available yet","amount":0.0,"source":"not available yet"}]},{"id":"5e6e5df9774e1bb9ab39561f","name":"Zitronensaft","unit":"kg for now","reciperefs":["recipe_OnePotPastamitBasilikum","recipe_OnePotPastaohneFleisch"],"refs":[{"recipeRef":"not available yet","amount":0.0,"source":"not available yet"}]},{"id":"5e6e5df9774e1bb9ab39562a","name":"Currypulver","unit":"kg for now","reciperefs":["recipe_OnePotPastamitWirsing","recipe_OnePotPastamitKürbis"],"refs":[{"recipeRef":"not available yet","amount":0.0,"source":"not available yet"}]},{"id":"5e6e5dfa774e1bb9ab395634","name":"Pfeffer aus der Mühle","unit":"kg for now","reciperefs":["recipe_OnePotPastamitParmesan"],"refs":[{"recipeRef":"not available yet","amount":0.0,"source":"not available yet"}]},{"id":"5e6e5dfa774e1bb9ab395649","name":"Muskatnusspulver","unit":"kg for now","reciperefs":["recipe_OnePotPastamitGorgonzola","recipe_OnePotPastamitTKSpinat","recipe_OnePotPastamitParmesan","recipe_OnePotPastamitKürbis"],"refs":[{"recipeRef":"not available yet","amount":0.0,"source":"not available yet"}]},{"id":"5e6e5dfa774e1bb9ab395662","name":"Rotwein","unit":"kg for now","reciperefs":["recipe_OnePotPastamitTomateundBasilikum"],"refs":[{"recipeRef":"not available yet","amount":0.0,"source":"not available yet"}]},{"id":"5e6e5dfa774e1bb9ab395690","name":"Hackfleisch","unit":"kg for now","reciperefs":["recipe_OnePotPastaBolognese"],"refs":[{"recipeRef":"not available yet","amount":0.0,"source":"not available yet"}]},{"id":"5e6e5dfa774e1bb9ab3956d2","name":"Limette","unit":"kg for now","reciperefs":["recipe_ThaiOnePotPasta"],"refs":[{"recipeRef":"not available yet","amount":0.0,"source":"not available yet"}]},{"id":"5e6e5dfa774e1bb9ab3956e1","name":"Chiliflocke","unit":"kg for now","reciperefs":["recipe_VeganeOnePotPastamitSpinat"],"refs":[{"recipeRef":"not available yet","amount":0.0,"source":"not available yet"}]},{"id":"5e6e5dfa774e1bb9ab3956ed","name":"Crème fraîche","unit":"kg for now","reciperefs":["recipe_OnePotPastamitMilch"],"refs":[{"recipeRef":"not available yet","amount":0.0,"source":"not available yet"}]},{"id":"5e6e5dfa774e1bb9ab3956f7","name":"Honig","unit":"kg for now","reciperefs":["recipe_OnePotPastamitPaprika"],"refs":[{"recipeRef":"not available yet","amount":0.0,"source":"not available yet"}]},{"id":"5e6e5dfa774e1bb9ab39570c","name":"Kümmel","unit":"kg for now","reciperefs":["recipe_OnePotPastamitWirsing"],"refs":[{"recipeRef":"not available yet","amount":0.0,"source":"not available yet"}]},{"id":"5e6e5dfa774e1bb9ab395721","name":"Garnele","unit":"kg for now","reciperefs":["recipe_OnePotPastamitSpinatundGarnelen"],"refs":[{"recipeRef":"not available yet","amount":0.0,"source":"not available yet"}]},{"id":"5e6e5dfa774e1bb9ab395749","name":"Paprikapulver","unit":"kg for now","reciperefs":["recipe_OnePotPastamitgetrocknetenTomaten"],"refs":[{"recipeRef":"not available yet","amount":0.0,"source":"not available yet"}]},{"id":"5e6e5dfb774e1bb9ab395775","name":"Erdnussöl","unit":"kg for now","reciperefs":["recipe_AsiatischeOnePotPasta"],"refs":[{"recipeRef":"not available yet","amount":0.0,"source":"not available yet"}]},{"id":"5e6e5dfb774e1bb9ab395780","name":"Thymianblättchen","unit":"kg for now","reciperefs":["recipe_KalorienarmeOnePotPasta","recipe_OnePotPastamitMilch"],"refs":[{"recipeRef":"not available yet","amount":0.0,"source":"not available yet"}]},{"id":"5e6e5dfb774e1bb9ab3957a1","name":"Ricotta","unit":"kg for now","reciperefs":["recipe_OnePotPastaohneFleisch"],"refs":[{"recipeRef":"not available yet","amount":0.0,"source":"not available yet"}]},{"id":"5e6e5dfb774e1bb9ab3957ad","name":"Reisnudel","unit":"kg for now","reciperefs":["recipe_ThaiOnePotPasta"],"refs":[{"recipeRef":"not available yet","amount":0.0,"source":"not available yet"}]},{"id":"5e6e5dfb774e1bb9ab3957b7","name":"Sesamsamen","unit":"kg for now","reciperefs":["recipe_VeganeOnePotPastamitSpinat"],"refs":[{"recipeRef":"not available yet","amount":0.0,"source":"not available yet"}]},{"id":"5e6e5dfb774e1bb9ab3957d0","name":"Majoranblatt","unit":"kg for now","reciperefs":["recipe_OnePotPastamitPaprika"],"refs":[{"recipeRef":"not available yet","amount":0.0,"source":"not available yet"}]},{"id":"5e6e5dfb774e1bb9ab3957de","name":"Oregano","unit":"kg for now","reciperefs":["recipe_OnePotPastamitBasilikum","recipe_OnePotPastaBolognese"],"refs":[{"recipeRef":"not available yet","amount":0.0,"source":"not available yet"}]},{"id":"5e6e5dfb774e1bb9ab3957e8","name":"Emmentaler","unit":"kg for now","reciperefs":["recipe_OnePotPastamitWirsing"],"refs":[{"recipeRef":"not available yet","amount":0.0,"source":"not available yet"}]},{"id":"5e6e5dfb774e1bb9ab3957f3","name":"Petersilie","unit":"kg for now","reciperefs":["recipe_OnePotPastamitParmesan"],"refs":[{"recipeRef":"not available yet","amount":0.0,"source":"not available yet"}]},{"id":"5e6e5dfb774e1bb9ab39580d","name":"Sonnenblumenkern","unit":"kg for now","reciperefs":["recipe_OnePotPastamitGorgonzola"],"refs":[{"recipeRef":"not available yet","amount":0.0,"source":"not available yet"}]},{"id":"5e6e5dfb774e1bb9ab395887","name":"Dillblätter","unit":"kg for now","reciperefs":["recipe_OnePotPastamitLachsundBrokkoli"],"refs":[{"recipeRef":"not available yet","amount":0.0,"source":"not available yet"}]},{"id":"5e6e5dfb774e1bb9ab39589b","name":"Fischsauce","unit":"kg for now","reciperefs":["recipe_ThaiOnePotPasta"],"refs":[{"recipeRef":"not available yet","amount":0.0,"source":"not available yet"}]},{"id":"5e6e5dfb774e1bb9ab3958a5","name":"Limettensaft","unit":"kg for now","reciperefs":["recipe_VeganeOnePotPastamitSpinat","recipe_AsiatischeOnePotPasta"],"refs":[{"recipeRef":"not available yet","amount":0.0,"source":"not available yet"}]},{"id":"5e6e5dfc774e1bb9ab395960","name":"Zitronensaft n. Geschmack","unit":"kg for now","reciperefs":["recipe_OnePotPastamitGorgonzola"],"refs":[{"recipeRef":"not available yet","amount":0.0,"source":"not available yet"}]},{"id":"5e6e5dfc774e1bb9ab3959c6","name":"Safranpulver","unit":"kg for now","reciperefs":["recipe_OnePotPastamitZitrone"],"refs":[{"recipeRef":"not available yet","amount":0.0,"source":"not available yet"}]},{"id":"5e6e5dfc774e1bb9ab395a14","name":"Agavendicksaft","unit":"kg for now","reciperefs":["recipe_OnePotPastaohneFleisch"],"refs":[{"recipeRef":"not available yet","amount":0.0,"source":"not available yet"}]},{"id":"5e6e5dfc774e1bb9ab395a2a","name":"Sojasauce","unit":"kg for now","reciperefs":["recipe_ThaiOnePotPasta","recipe_AsiatischeOnePotPasta"],"refs":[{"recipeRef":"not available yet","amount":0.0,"source":"not available yet"}]},{"id":"5e6e5dfc774e1bb9ab395a5e","name":"Pecorino","unit":"kg for now","reciperefs":["recipe_OnePotPastamitBasilikum"],"refs":[{"recipeRef":"not available yet","amount":0.0,"source":"not available yet"}]},{"id":"5e6e5dfc774e1bb9ab395a88","name":"Ahornsirup","unit":"kg for now","reciperefs":["recipe_OnePotPastamitTomateundBasilikum"],"refs":[{"recipeRef":"not available yet","amount":0.0,"source":"not available yet"}]},{"id":"5e6e5dfc774e1bb9ab395a93","name":"Pinienkern","unit":"kg for now","reciperefs":["recipe_OnePotPastamitgetrocknetenTomaten"],"refs":[{"recipeRef":"not available yet","amount":0.0,"source":"not available yet"}]},{"id":"5e6e5dfd774e1bb9ab395ad8","name":"Sprosse","unit":"kg for now","reciperefs":["recipe_ThaiOnePotPasta"],"refs":[{"recipeRef":"not available yet","amount":0.0,"source":"not available yet"}]},{"id":"5e6e5dfd774e1bb9ab395b0f","name":"Rucola","unit":"kg for now","reciperefs":["recipe_OnePotPastamitgetrocknetenTomaten"],"refs":[{"recipeRef":"not available yet","amount":0.0,"source":"not available yet"}]},{"id":"5e6e5dfd774e1bb9ab395b75","name":"Kreuzkümmel","unit":"kg for now","reciperefs":["recipe_OnePotPastaohneFleisch"],"refs":[{"recipeRef":"not available yet","amount":0.0,"source":"not available yet"}]},{"id":"5e6e5dfd774e1bb9ab395bc9","name":"Chilipulver","unit":"kg for now","reciperefs":["recipe_OnePotPastaohneFleisch"],"refs":[{"recipeRef":"not available yet","amount":0.0,"source":"not available yet"}]},{"id":"5e6e5dfd774e1bb9ab395bd8","name":"Nudel","unit":"kg for now","reciperefs":["recipe_OnePotPastaBolognese"],"refs":[{"recipeRef":"not available yet","amount":0.0,"source":"not available yet"}]},{"id":"5e6e5dfd774e1bb9ab395be3","name":"Chinesische Nudeln","unit":"kg for now","reciperefs":["recipe_AsiatischeOnePotPasta"],"refs":[{"recipeRef":"not available yet","amount":0.0,"source":"not available yet"}]},{"id":"5e6e5dfd774e1bb9ab395c26","name":"Koriandergrün","unit":"kg for now","reciperefs":["recipe_AsiatischeOnePotPasta"],"refs":[{"recipeRef":"not available yet","amount":0.0,"source":"not available yet"}]},{"id":"5f625a617dc6ef2f2bb0f9dd","name":"Gurke","unit":"count","reciperefs":["ref_gurkensalat","ref_bunterSalat"],"refs":[{"recipeRef":"ref_Gurkensalat","amount":1.0,"source":null},{"recipeRef":"ref_bunterSalat","amount":0.5,"source":null}]}]

# Get all recipes

Returns a list of all recipes in mongo collection

## Request:

``` http
GET /api/recipes/all HTTP/1.1
Host: localhost:8080
```

### Request response Body

    [{"id":"5e6e0f4c774e1bb9ab1e8a01","recipeRef":"recipe_OnePotPastamitParmesan","title":"One Pot Pasta mit Parmesan","ingredientCount":10,"recipeTeaser":"Wir lieben Käse! Und ganz besonders diese One Pot Pasta mit Parmesan. Weil sie dank der Kombi aus Sahne und Käse so lecker cremig daherkommt. Ein wenig Zitrone bringt die nötige Leichtigkeit. ","tags":null,"source":"https://www.daskochrezept.de/rezepte/one-pot-pasta-mit-parmesan","ingredients":null},{"id":"5e6e0f4c774e1bb9ab1e8a2f","recipeRef":"recipe_KalorienarmeOnePotPasta","title":"Kalorienarme One Pot Pasta","ingredientCount":6,"recipeTeaser":"Wieder mal Diät angesagt? Dann ab an den Herd und One Pot Pasta ganz kalorienarm gekocht. Ja, das geht wirklich! An die Pasta kommen nämlich lediglich frische Zutaten wie Tomaten, Knoblauch und Thymian. ","tags":null,"source":"https://www.daskochrezept.de/rezepte/kalorienarme-one-pot-pasta","ingredients":null},{"id":"5e6e0f4d774e1bb9ab1e8a5b","recipeRef":"recipe_OnePotPastamitTKSpinat","title":"One Pot Pasta mit TK Spinat","ingredientCount":8,"recipeTeaser":"Es ist Sonntag und du hast keinen frischen Spinat zur Hand? Kein Problem: Die One Pot Pasta mit TK Spinat rettet dir den Tag! Überhaupt ist sie mit Mascarpone, Parmesan und 15 Minuten Zubereitungszeit ein echtes Highlight. We like! ","tags":null,"source":"https://www.daskochrezept.de/rezepte/one-pot-pasta-mit-tk-spinat","ingredients":null},{"id":"5e6e0f4d774e1bb9ab1e8a70","recipeRef":"recipe_VeganeOnePotPastamitSpinat","title":"Vegane One Pot Pasta mit Spinat","ingredientCount":8,"recipeTeaser":"Schon mal vegane One Pot Pasta mit Spinat probiert? Falls nicht, ist das deine Chance! Die Pasta kommt mit Chili, Sesamöl und Limette auf deinen Teller. Schnell nachkochen, weil lecker und ganz ohne tierische Produkte!","tags":null,"source":"https://www.daskochrezept.de/rezepte/vegane-one-pot-pasta-mit-spinat","ingredients":null},{"id":"5e6e0f4d774e1bb9ab1e8a7a","recipeRef":"recipe_OnePotPastamitgetrocknetenTomaten","title":"One Pot Pasta mit getrockneten Tomaten","ingredientCount":10,"recipeTeaser":"Mhmm... One Pot Pasta mit getrockneten Tomaten schmeckt nach Italien. Penne mit knackigen Pinienkernen und leckerem Olivenöl bringen dir Urlaub auf den heimischen Teller. ","tags":null,"source":"https://www.daskochrezept.de/rezepte/one-pot-pasta-mit-getrockneten-tomaten","ingredients":null},{"id":"5e6e0f4d774e1bb9ab1e8a84","recipeRef":"recipe_OnePotPastamitZitrone","title":"One Pot Pasta mit Zitrone","ingredientCount":10,"recipeTeaser":"One Pot Pasta mit Zitrone wird so herrlich grün, weil du ganz viele Kräuter und knackigen grünen Spargel dazu gibst. Parmesan drübergehobelt, Gabel in die Hand und losgefuttert. Essen ist fertig! ","tags":null,"source":"https://www.daskochrezept.de/rezepte/one-pot-pasta-mit-zitrone","ingredients":null},{"id":"5e6e0f4d774e1bb9ab1e8a9d","recipeRef":"recipe_OnePotPastamitMilch","title":"One Pot Pasta mit Milch","ingredientCount":9,"recipeTeaser":"One Pot Pasta mit Milch steht heute auf deinem Speiseplan: mit Kapern, Lachsfilet und Brokkoli.Und als ob das noch nicht lecker genug wäre, wird das Ganze mit feinem Thymian abgerundet. Perfekt! ","tags":null,"source":"https://www.daskochrezept.de/rezepte/one-pot-pasta-mit-milch","ingredients":null},{"id":"5e6e0f4d774e1bb9ab1e8aaa","recipeRef":"recipe_OnePotPastamitBasilikum","title":"One Pot Pasta mit Basilikum","ingredientCount":9,"recipeTeaser":"One Pot Pasta mit Basilikum – was passt da perfekt dazu? Na klar, Tomaten, Olivenöl, Knoblauch, Oregano und ein Hauch frisch geriebener Pecorino. Eben alles, was Italien so zu bieten hat. ","tags":null,"source":"https://www.daskochrezept.de/rezepte/one-pot-pasta-mit-basilikum","ingredients":null},{"id":"5e6e0f4e774e1bb9ab1e8adf","recipeRef":"recipe_OnePotPastamitSpinatundGarnelen","title":"One Pot Pasta mit Spinat und Garnelen","ingredientCount":8,"recipeTeaser":"One Pot Pasta mit Spinat und Garnelen wünschst du dir? Bekommst du! Ratzfatz in unter 30 Minuten steht dieses leckere Nudelgericht bei dir auf dem Esstisch. ","tags":null,"source":"https://www.daskochrezept.de/rezepte/one-pot-pasta-mit-spinat-und-garnelen","ingredients":null},{"id":"5e6e0f4e774e1bb9ab1e8aec","recipeRef":"recipe_OnePotPastamitPaprika","title":"One Pot Pasta mit Paprika","ingredientCount":10,"recipeTeaser":"Schön bunt und superlecker: Das ist unsere One Pot Pasta mit Paprika. Zu den großen Gemüsestücken passen die lustigen, dicken Spiralnudeln ganz toll dazu. Käse für´s Herz und Basilikum für´s Auge und schon ist angerichtet. ","tags":null,"source":"https://www.daskochrezept.de/rezepte/one-pot-pasta-mit-paprika","ingredients":null},{"id":"5e6e0f4e774e1bb9ab1e8afd","recipeRef":"recipe_OnePotPastamitLachsundBrokkoli","title":"One Pot Pasta mit Lachs und Brokkoli","ingredientCount":9,"recipeTeaser":"One Pot Pasta mit Lachs und Brokkoli – wir können das nicht mal lesen, ohne direkt Hunger zu bekommen! Mascarpone, Weißwein und Bandnudeln machen die Verführung perfekt. ","tags":null,"source":"https://www.daskochrezept.de/rezepte/one-pot-pasta-mit-lachs-und-brokkoli","ingredients":null},{"id":"5e6e0f4e774e1bb9ab1e8b07","recipeRef":"recipe_OnePotPastamitWirsing","title":"One Pot Pasta mit Wirsing","ingredientCount":9,"recipeTeaser":"One Pot Pasta mit Wirsing klingt erstmal nicht nach dem Lieblingsgericht der Kids – aber mit Leberkäse, bunten Nudeln und Emmentaler sieht die Welt doch schon gleich ganz anders aus oder?","tags":null,"source":"https://www.daskochrezept.de/rezepte/one-pot-pasta-mit-wirsing","ingredients":null},{"id":"5e6e0f4e774e1bb9ab1e8b1d","recipeRef":"recipe_OnePotPastamitTomateundBasilikum","title":"One Pot Pasta mit Tomate und Basilikum","ingredientCount":11,"recipeTeaser":"One Pot Pasta Tomate Basilikum. Punkt. Gute Tomaten, frischer Basilikum, feine Pasta – das ist alles, was du nach einem stressigen Tag brauchst. Das Beste: In gerade mal 20 Minuten ist das Soulfood auf deinem Teller. ","tags":null,"source":"https://www.daskochrezept.de/rezepte/one-pot-pasta-mit-tomate-und-basilikum","ingredients":null},{"id":"5e6e0f4e774e1bb9ab1e8b5e","recipeRef":"recipe_OnePotPastamitBrokkoli","title":"One Pot Pasta mit Brokkoli","ingredientCount":10,"recipeTeaser":"One Pot Pasta Brokkoli Love! Jawohl, wir sind verliebt in diese Kombi aus Nudeln, Brokkoli, Erbsen und Champignons. Noch nicht überzeugt? Dann haben wir noch ein Zauberwort für dich: Par-me-san! ","tags":null,"source":"https://www.daskochrezept.de/rezepte/one-pot-pasta-mit-brokkoli","ingredients":null},{"id":"5e6e0f4e774e1bb9ab1e8b8d","recipeRef":"recipe_ThaiOnePotPasta","title":"Thai One Pot Pasta","ingredientCount":13,"recipeTeaser":"Thai One Pot Pasta – das sind Nudeln auf Asiatisch. Mit einer Riesengarnele als Highlight, umgeben von Kokosöl, Erdnüssen, Chili, Sprossen, Fischsauce und Frühlingszwiebeln. Stäbchen griffbereit halten!","tags":null,"source":"https://www.daskochrezept.de/rezepte/thai-one-pot-pasta","ingredients":null},{"id":"5e6e0f4e774e1bb9ab1e8b9a","recipeRef":"recipe_OnePotPastamitGorgonzola","title":"One Pot Pasta mit Gorgonzola","ingredientCount":10,"recipeTeaser":"Wir geben´s zu: Diese One Pot Pasta mit Gorgonzola ist nichts für eine Diät. Aber manchmal muss man sich auch was gönnen, oder? Und was wäre da besser geeignet, als ein Gericht mit Nudeln, Gorgonzola, Knoblauch und Spinat.","tags":null,"source":"https://www.daskochrezept.de/rezepte/one-pot-pasta-mit-gorgonzola","ingredients":null},{"id":"5e6e0f4e774e1bb9ab1e8ba9","recipeRef":"recipe_OnePotPastamitKürbis","title":"One Pot Pasta mit Kürbis","ingredientCount":12,"recipeTeaser":"Sag Hallo zu deinem heutigen Mittagessen: One Pot Pasta mit Kürbis! Feine Penne mit Speck, Kürbis, Salbei und Olivenöl. Mehr Worte sind nicht nötig...","tags":null,"source":"https://www.daskochrezept.de/rezepte/one-pot-pasta-mit-kuerbis","ingredients":null},{"id":"5e6e0f4f774e1bb9ab1e8bb5","recipeRef":"recipe_OnePotPastaBolognese","title":"One Pot Pasta Bolognese","ingredientCount":13,"recipeTeaser":"One Pot Pasta Bolognese – oder wie wir sagen: Willkommen in Little Italy! Der Klassiker unserer lieben italienischen Freunde ist ein absolutes Muss auf unserem kulinarischen Wochenplan. Frischer Basilikum drauf und reingehauen! ","tags":null,"source":"https://www.daskochrezept.de/rezepte/one-pot-pasta-bolognese","ingredients":null},{"id":"5e6e0f4f774e1bb9ab1e8bc6","recipeRef":"recipe_AsiatischeOnePotPasta","title":"Asiatische One Pot Pasta ","ingredientCount":14,"recipeTeaser":"Du liebst Pad Thai? Dann wirst du diese asiatische One Pot Pasta vergöttern. Ganz klassisch mit Currypaste, Erdnussöl und Ingwer, Sojasauce, Kokosmilch und natürlich Mienudeln. Hallo Urlaub....","tags":null,"source":"https://www.daskochrezept.de/rezepte/asiatische-one-pot-pasta","ingredients":null},{"id":"5e6e0f4f774e1bb9ab1e8bde","recipeRef":"recipe_OnePotPastaohneFleisch","title":"One Pot Pasta ohne Fleisch","ingredientCount":17,"recipeTeaser":"Wie wäre es heute mal mit Vegetarisch? One Pot Pasta ohne Fleisch ist nämlich auch möglich. Anstelle von Fleisch oder Fisch gibts ganz einfach die Mega-Ladung Gemüse und ganz viel leckeren Parmesan. ","tags":null,"source":"https://www.daskochrezept.de/rezepte/one-pot-pasta-ohne-fleisch","ingredients":null},{"id":"5ec3a13fd67b387f47154321","recipeRef":"recipe_testRecipe","title":"test Recipe","ingredientCount":5,"recipeTeaser":"Rezept zum Testen des Endpoints","tags":null,"source":"no link at all","ingredients":["Knoblauchzehe","Schalotte","Babyspinat","Gemüsebrühe","Spaghetti","Salz und Pfeffer","Sahne","Garnele"]},{"id":"5f4dffb764b0d2b8a76eb8ba","recipeRef":"recipe_OnePotPastamitSpinatundLachs","title":"One Pot Pasta mit Spinat und Lachs","ingredientCount":7,"recipeTeaser":"Lecker und leicht: One Pot Pasta mit Spinat und Lachs überzeugt nicht nur optisch auf dem Teller, sondern dank frischem Knoblauch und Spinat auch geschmacklich im Bauch. Versprochen! ","tags":null,"source":"https://www.daskochrezept.de/rezepte/one-pot-pasta-mit-spinat-und-lachs","ingredients":null},{"id":"5f4dffbb64b0d2b8a76ebb2e","recipeRef":"recipe_OnePotPastaCarbonara","title":"One Pot Pasta Carbonara","ingredientCount":9,"recipeTeaser":"Cremig, sahnig, mit Speck und ganz viel Liebe: One Pot Pasta Carbonara geht nicht nur super fix, sondern lässt auch alle Foodie-Herzen höher schlagen. Wir träumen dann mal von Italien...","tags":null,"source":"https://www.daskochrezept.de/rezepte/one-pot-pasta-carbonara","ingredients":null},{"id":"5f4dffbb64b0d2b8a76ebb89","recipeRef":"recipe_OnePotPastamitChampignons","title":"One Pot Pasta mit Champignons","ingredientCount":10,"recipeTeaser":"One Pot Pasta mit Champignons klingt simpel. Und das ist es auch. Aber dank Kokosmilch, Knoblauch und Ingwer wird die Pasta eben doch zum Star deines Dinners. Und das, obwohl du nur eine halbe Stunde dafür gebraucht hast. ","tags":null,"source":"https://www.daskochrezept.de/rezepte/one-pot-pasta-mit-champignons-0","ingredients":null},{"id":"5f4dffbb64b0d2b8a76ebbc4","recipeRef":"recipe_One-Pot-PastamitgrünemSpargel","title":"One-Pot-Pasta mit grünem Spargel","ingredientCount":9,"recipeTeaser":"One-Pot-Pasta mit grünem Spargel ... das ist: Pasta, Spargel, Basilikum, Mandeln und Olivenöl – ein himmlisches Match! Dann kommt auch noch Käse oben drauf ...","tags":null,"source":"https://www.daskochrezept.de/rezepte/one-pot-pasta-mit-gruenem-spargel","ingredients":null},{"id":"5f4dffbc64b0d2b8a76ebbdb","recipeRef":"recipe_OnePotPasta","title":"One Pot Pasta","ingredientCount":8,"recipeTeaser":"Ein supereinfaches Nudelrezept, das du lieben wirst: Bei der One Pot Pasta werden Tomaten, Zucchini und Zwiebeln direkt mit den Nudeln gekocht. So ist das Gericht im Handumdrehen fertig!","tags":null,"source":"https://www.daskochrezept.de/rezepte/one-pot-pasta","ingredients":null}]

# Get Recipe by reference

There are some Datasets in MongoDB Collection. Test snippet
**get-by-ref-mongo** has reference to one of these datasets. Whereas
test snippet **get-by-ref** shows a new generated dataset

## Request Parameters

| Parameter   | Description                           |
| ----------- | ------------------------------------- |
| `recipeRef` | The reference of the requested recipe |

/api/recipes/{recipeRef}

## Response Fields:

| Path              | Type     | Description                                          |
| ----------------- | -------- | ---------------------------------------------------- |
| `recipeRef`       | `String` | Reference of recipe                                  |
| `title`           | `String` | Recipe Title                                         |
| `ingredientCount` | `Number` | count of ingredients needed for this recipe          |
| `recipeTeaser`    | `String` | teaser for recipe                                    |
| `tags`            | `Null`   | collection of recipe categories as tags. not set yet |
| `source`          | `String` | link to source of recipe                             |
| `ingredients`     | `Null`   | list of all ingredients                              |

## Request of new generated dataset::

``` http
GET /api/recipes/recipe_testRecipe HTTP/1.1
Host: localhost:8080
```

## Request response Body

    {"id":"5f625a617dc6ef2f2bb0f9df","recipeRef":"recipe_testRecipe","title":"test Recipe","ingredientCount":5,"recipeTeaser":"Rezept zum Testen des Endpoints","tags":null,"source":"no link at all","ingredients":null}

## Request of Mongo Dataset:

``` http
GET /api/recipes/recipe_ThaiOnePotPasta HTTP/1.1
Host: localhost:8080
```

## Request response Body

    {"id":"5e6e0f4e774e1bb9ab1e8b8d","recipeRef":"recipe_ThaiOnePotPasta","title":"Thai One Pot Pasta","ingredientCount":13,"recipeTeaser":"Thai One Pot Pasta – das sind Nudeln auf Asiatisch. Mit einer Riesengarnele als Highlight, umgeben von Kokosöl, Erdnüssen, Chili, Sprossen, Fischsauce und Frühlingszwiebeln. Stäbchen griffbereit halten!","tags":null,"source":"https://www.daskochrezept.de/rezepte/thai-one-pot-pasta","ingredients":null}

## Recipe Not Found

``` http
HTTP/1.1 404 Not Found
Vary: Origin
Vary: Access-Control-Request-Method
Vary: Access-Control-Request-Headers
```

# Get Recipe Match

Returns recipes in case of 100% ingredient match

## Request:

``` http
POST /api/match HTTP/1.1
Content-Type: application/json;charset=UTF-8
Host: localhost:8080
Content-Length: 107

["Knoblauchzehe","Schalotte","Babyspinat","Gemüsebrühe","Spaghetti","Salz und Pfeffer","Sahne","Garnele"]
```

## Request Body:

    ["Knoblauchzehe","Schalotte","Babyspinat","Gemüsebrühe","Spaghetti","Salz und Pfeffer","Sahne","Garnele"]

## Request response body:

    [{"id":"5e6e0f4e774e1bb9ab1e8adf","recipeRef":"recipe_OnePotPastamitSpinatundGarnelen","title":"One Pot Pasta mit Spinat und Garnelen","ingredientCount":8,"recipeTeaser":"One Pot Pasta mit Spinat und Garnelen wünschst du dir? Bekommst du! Ratzfatz in unter 30 Minuten steht dieses leckere Nudelgericht bei dir auf dem Esstisch. ","tags":null,"source":"https://www.daskochrezept.de/rezepte/one-pot-pasta-mit-spinat-und-garnelen","ingredients":null}]

## Recipe Match - Ingredient in stack Not Found

    ["Knoblauchzehhhe","Schalotte","Babyspinat","Gemüsebrühe","Spaghetti","Salz und Pfeffer","Sahne","Garnele"]

``` http
HTTP/1.1 404 Not Found
Vary: Origin
Vary: Access-Control-Request-Method
Vary: Access-Control-Request-Headers
```

## Recipe Match - No matches found: No Content

    ["Knoblauchzehe","Schalotte"]

``` http
HTTP/1.1 204 No Content
Vary: Origin
Vary: Access-Control-Request-Method
Vary: Access-Control-Request-Headers
```

## Recipe Match: error in stack

    "[[Knoblauchzehe, Schalotte]]"

``` http
HTTP/1.1 400 Bad Request
Vary: Origin
Vary: Access-Control-Request-Method
Vary: Access-Control-Request-Headers
```
