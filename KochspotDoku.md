## Get Ingredient By Name

some changes here in doc.adoc …​.

### Sample Request

``` http
GET /api/ingredients/Gurke HTTP/1.1
Host: localhost:8080
```

## Sample Response Body

    {"id":"5e591103a534d311d3407d0e","name":"Gurke","unit":"count","reciperefs":["ref_gurkensalat","ref_bunterSalat"],"refs":[{"recipeRef":"ref_Gurkensalat","amount":1.0,"source":null},{"recipeRef":"ref_bunterSalat","amount":0.5,"source":null}]}
