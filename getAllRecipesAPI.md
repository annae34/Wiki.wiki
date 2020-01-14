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