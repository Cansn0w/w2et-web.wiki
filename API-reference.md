# Server API endpoints specification

## Introduction

An API endpoint is a url that the server responses.

This document records all API endpoints implemented in the project and their usage.

This API server accepts requests body in json format and most endpoints will response in json format.

The following records will be in format:

Method url:id?query&[optional query]
Description: Purpose and usage
Parameters: list of parameters
Response: {Response format}
Example request: {json request}
Example response: {json response}

## Endpoints

### GET /restaurant/@longitude,latitude[?d=distance_in_meters]

*Description*
Get a list of restaurants within distance_in_meters of a geo location

*Parameters*
longitude - longitude as a decimal number within range -180 to 180
latitude - latitude as a decimal number within range -180 to 180
d - distange as a positive integer

*Response*
Http 200 - OK - Contains a list of restaurants in json
Or
Http 400 - Bad request - Indicating the request is invalid

*Example request*
GET /restaurant/@-33.8882201,151.1941199

*Example response*
[
   {
      "name":"Twenty 8 Acres",
      "address":"Shop 1,74-80 Ivy St,Darlington,Sydney New South Wales 2008,Australia",
      "image":"https://s3-media2.fl.yelpcdn.com/bphoto/Q0AQIqNFP-nWs0QKJvsbsg/ms.jpg",
      "coordinate":"-33.889359,151.195694",
      "id":"twenty-8-acres-sydney",
      "url":"https://www.yelp.com/biz/twenty-8-acres-sydney?adjust_creative=pae2zDidec39XntRIintqw&utm_campaign=yelp_api&utm_medium=api_v2_search&utm_source=pae2zDidec39XntRIintqw",
      "categories":[
         {
            "category":"Cafes"
         },
         {
            "category":"Breakfast & Brunch"
         },
         {
            "category":"Modern Australian"
         }
      ]
   },
   {
      "name":"Tripod Cafe",
      "address":"262 Abercrombie St,Darlington,Redfern New South Wales 2016,Australia",
      "image":"https://s3-media2.fl.yelpcdn.com/bphoto/-K5dz6au1zf_B66JxidXBw/ms.jpg",
      "coordinate":"-33.891449,151.19574",
      "id":"tripod-cafe-redfern",
      "url":"https://www.yelp.com/biz/tripod-cafe-redfern?adjust_creative=pae2zDidec39XntRIintqw&utm_campaign=yelp_api&utm_medium=api_v2_search&utm_source=pae2zDidec39XntRIintqw",
      "categories":[
         {
            "category":"Cafes"
         },
         {
            "category":"Coffee & Tea"
         }
      ]
   }
   ...
]


### GET /restaurant/:id

*Description*
Get detialed information about a particular restaurant specified by the id.

*Parameters*
id - a dash seperated string, can be obtained from restaurants listing endpoint

*Response*
Http 200 - OK - Contains a JavaScript object in json describing the restaurant
Or
Http 404 - Not Found - Indicating no restaurant with such id can be found

*Example request*
GET /restaurant/twenty-8-acres-sydney

*Example response*
{
   "name":"Twenty 8 Acres",
   "address":"Shop 1,74-80 Ivy St,Darlington,Sydney New South Wales 2008,Australia",
   "image":"https://s3-media2.fl.yelpcdn.com/bphoto/Q0AQIqNFP-nWs0QKJvsbsg/ms.jpg",
   "coordinate":"-33.889359,151.195694",
   "id":"twenty-8-acres-sydney",
   "url":"https://www.yelp.com/biz/twenty-8-acres-sydney?adjust_creative=pae2zDidec39XntRIintqw&utm_campaign=yelp_api&utm_medium=api_v2_search&utm_source=pae2zDidec39XntRIintqw",
   "categories":[
      {
         "category":"Cafes"
      },
      {
         "category":"Breakfast & Brunch"
      },
      {
         "category":"Modern Australian"
      }
   ]
}

### PUT /restaurant/:id

*Description*
Add a restaurant to the user's favourite list
This request will not fail if the restaurant is already on the favourite list.

*Parameters*
Authorization - a token acquired from the server opun successful login, should be sent to the server within the request header
id - a dash seperated string, can be obtained from restaurants listing endpoint

*Response*
Http 204 - OK with no content - Indicating a successful update
Or
Http 404 - Not found - Indicating the supplied id does not exist
Or
Http 403 - forbidden - Indicating the Authorization token is missing or incorrect

*Example request*
PUT /restaurant/twenty-8-acres-sydney
headers = {
    "Authorization": "Token xxx-this-is-a-fake-token-for-exmaple-xxx"
}

*Example response*
Http 204


### DELETE /restaurant/:id

*Description*
Remove a restaurant from the user's favourite list
This request will not fail if the restaurant is not on the favourite list.

*Parameters*
Authorization - a token acquired from the server opun successful login, should be sent to the server within the request header
id - a dash seperated string, can be obtained from restaurants listing endpoint

*Response*
Http 204 - OK with no content - Indicating a successful update
Or
Http 404 - Not found - Indicating the supplied id does not exist
Or
Http 403 - forbidden - Indicating the Authorization token is missing or incorrect

*Example request*
DELETE /restaurant/twenty-8-acres-sydney
headers = {
    "Authorization": "Token xxx-this-is-a-fake-token-for-exmaple-xxx"
}

*Example response*
Http 204


### GET /recipe/search?q=ingredient[&cuisine=cuisine][&diet=diet]&[intolerances=intolerances]&[in_grd=includ_ingredients]&[out_ingrd=excluded_ingredients]

*Description*
Get a list of recipes according to the requirements.

*Parameters*
ingredient - ingredient that the recipe is designed for
cuisine - cuisine of the desired recipe
diet - diet of the desired recipe
intolerances - any allegy or dislikes that must be excluded
includ_ingredients - ingredient that's also prefered
excluded_ingredients - ingredient that's predered to avoid

*Response*
Http 200 - OK - Contains a list of number which are ids of recipes.
Or
Http 400 - Not Found - Indicating no recipe with such id is found

*Example request*
GET /recipe/search?q=eggplant&cuisine=chinese&diet=vegetarian&intolerances=peanut

*Example response*
[610529,602275,10254]


### GET /recipe/:id

*Description*
Get detialed information of a particular recipe specified by the id.

*Parameters*
id - an integer as string, can be obtained from recipe listing endpoint

*Response*
Http 200 - OK - Contains a JavaScript object in json format

*Example request*
GET /recipe/610529

*Example response*
{
   "spoonacular_id":"610529",
   "name":"Chinese Vegan PotStickers",
   "image":"https://spoonacular.com/recipeImages/Chinese-Vegan-PotStickers-610529.jpg",
   "url":"https://spoonacular.com/chinese-vegan-potstickers-610529",
   "instructions":"Peel the eggplants, cut into small cubes and then soak the cubes in salted water for around 10 minutes. Transfer out and drain. This will help to reduce the oil absorbed by the eggplants in stir-fry process. In a sauce pan, heat up around 1/2 tablespoon of vegetable cooking oil and then stir fry eggplants with mashed garlic until soft. Transfer out. In a large bowl, mix stir-fried eggplants, mung bean sections, coriander, green onion and shitake mushroom with salt, light soy sauce and Chinese five spice powder. Assemble the potstickers one by one. Brush some oil on a pan; lay the potstickers and saut with medium fire until golden brown. In order to make sure the potstickers are cooked toughly, I would suggest pouring around 1 tablespoon warm water after saut the bottom side to golden brown. The theory is to steam other parts of the potstickers with vapour. Turn the potstickers over from time to time. Transfer out when the water added are evaporated and potstickers become crispy again. Serve immediately or with chili sauce you prefer.",
   "duration":30,
   "ingredients":[
      {
         "name":"garlic cloves",
         "image":"https://spoonacular.com/cdn/ingredients_100x100/garlic.jpg"
      },
      {
         "name":"salt and pepper",
         "image":"https://spoonacular.com/cdn/ingredients_100x100/salt.jpg"
      },
      {
         "name":"ground coriander",
         "image":"https://spoonacular.com/cdn/ingredients_100x100/ground-coriander.jpg"
      },
      {
         "name":"water",
         "image":"https://spoonacular.com/cdn/ingredients_100x100/water.jpg"
      },
      {
         "name":"eggplants",
         "image":"https://spoonacular.com/cdn/ingredients_100x100/eggplant.jpg"
      },
      {
         "name":"five spice powder",
         "image":"https://spoonacular.com/cdn/ingredients_100x100/chinese-five-spice-powder.png"
      },
      {
         "name":"green onion",
         "image":"https://spoonacular.com/cdn/ingredients_100x100/green-onion.jpg"
      },
      {
         "name":"light soy sauce",
         "image":"https://spoonacular.com/cdn/ingredients_100x100/soy-sauce.jpg"
      },
      {
         "name":"mung bean sprouts",
         "image":"https://spoonacular.com/cdn/ingredients_100x100/bean-sprouts.jpg"
      },
      {
         "name":"mushrooms",
         "image":"https://spoonacular.com/cdn/ingredients_100x100/mushrooms.jpg"
      },
      {
         "name":"tamale wrappers",
         "image":"https://spoonacular.com/cdn/ingredients_100x100/corn-husks.jpg"
      },
      {
         "name":"vegetable oil cooking spray",
         "image":"https://spoonacular.com/cdn/ingredients_100x100/cooking-spray.jpg"
      }
   ],
   "vegetarian":true,
   "dairyFree":true,
   "glutenFree":true
}


### PUT /recipe/:id

*Description*
Add a recipe to the user's favourite list
This request will not fail if the recipe is already on the favourite list.

*Parameters*
Authorization - a token acquired from the server opun successful login, should be sent to the server within the request header
id - an integer as string, can be obtained from restaurants listing endpoint

*Response*
Http 204 - OK with no content - Indicating a successful update
Or
Http 404 - Not found - Indicating the supplied id does not exist
Or
Http 403 - forbidden - Indicating the Authorization token is missing or incorrect

*Example request*
PUT /recipe/610529
headers = {
    "Authorization": "Token xxx-this-is-a-fake-token-for-exmaple-xxx"
}

*Example response*
Http 204


### DELETE /recipe/:id

*Description*
Remove a recipe from the user's favourite list
This request will not fail if the restaurant is not on the favourite list.

*Parameters*
Authorization - a token acquired from the server opun successful login, should be sent to the server within the request header
id - a dash seperated string, can be obtained from restaurants listing endpoint

*Response*
Http 204 - OK with no content - Indicating a successful update
Or
Http 404 - Not found - Indicating the supplied id does not exist
Or
Http 403 - forbidden - Indicating the Authorization token is missing or incorrect

*Example request*
DELETE /recipe/610529
headers = {
    "Authorization": "Token xxx-this-is-a-fake-token-for-exmaple-xxx"
}

*Example response*
Http 204


### GET /account/profile/

*Description*
Get user information

*Parameters*
Authorization - a token acquired from the server opun successful login, should be sent to the server within the request header

*Response*
Http 200 - OK - Contains user information in a JavaScript object
Or
Http 403 - forbidden - Indicating the Authorization token is missing or incorrect

*Example request*
GET /account/profile/
headers = {
    "Authorization": "Token xxx-this-is-a-fake-token-for-exmaple-xxx"
}

*Example response*
{
    "username":"testname",
    "image": null,
    "email": "test@what2eattoday.com"
}


### PUT /account/profile/

*Description*
Update user information, this method requires all information are provided upon updating.

*Parameters*
Authorization - a token acquired from the server opun successful login, should be sent to the server within the request header
information - an JavaScript object in json that encodes all user information.

*Response*
Http 200 - OK
Or
Http 400 - Bad request - Indicating the request is invalid such as missing content
Or
Http 403 - forbidden - Indicating the Authorization token is missing or incorrect

*Example request*
PUT /account/profile/
data = {
    "username": "somename"
    "image": "someimage"
}
headers = {
    "Authorization": "Token xxx-this-is-a-fake-token-for-exmaple-xxx"
}

*Example response*
http 200


### PATCH /account/profile/

*Description*
Update user information, this method allow partial information to be updated.

*Parameters*
Authorization - a token acquired from the server opun successful login, should be sent to the server within the request header
information - an JavaScript object in json that encodes user information to be updated

*Response*
Http 200 - OK - Contains user information in a JavaScript object
Or
Http 400 - Bad request - Indicating the request is invalid
Or
Http 403 - forbidden - Indicating the Authorization token is missing or incorrect

*Example request*
PUT /account/profile/
data = {
    "image": "someimage"
}
headers = {
    "Authorization": "Token xxx-this-is-a-fake-token-for-exmaple-xxx"
}

*Example response*
{
    "username":"testname",
    "image": null,
    "email": "test@what2eattoday.com"
}


### GET /account/user/
*This endpoint is an alias of GET /account/profile/*


### PUT /account/user/
*This endpoint is an alias of PUT /account/profile/*


### GET /account/user/
*This endpoint is an alias of GET /account/profile/*


### GET /account/favourite/restaurants/

*Description*
Get a list of restaurant which the used marked favourite

*Parameters*
Authorization - a token acquired from the server opun successful login, should be sent to the server within the request header

*Response*
Http 200 - OK - Contains a list of restaurant information in json which is in the same format with restaurant listing api endpoint
Or
Http 403 - forbidden - Indicating the Authorization token is missing or incorrect

*Example request*
GET /account/favourite/restaurants/
headers = {
    "Authorization": "Token xxx-this-is-a-fake-token-for-exmaple-xxx"
}

*Example response*
[
   {
      "name":"Twenty 8 Acres",
      "address":"Shop 1,74-80 Ivy St,Darlington,Sydney New South Wales 2008,Australia",
      "image":"https://s3-media2.fl.yelpcdn.com/bphoto/Q0AQIqNFP-nWs0QKJvsbsg/ms.jpg",
      "coordinate":"-33.889359,151.195694",
      "id":"twenty-8-acres-sydney",
      "url":"https://www.yelp.com/biz/twenty-8-acres-sydney?adjust_creative=pae2zDidec39XntRIintqw&utm_campaign=yelp_api&utm_medium=api_v2_search&utm_source=pae2zDidec39XntRIintqw",
      "categories":[
         {
            "category":"Cafes"
         },
         {
            "category":"Breakfast & Brunch"
         },
         {
            "category":"Modern Australian"
         }
      ]
   },
   {
      "name":"Tripod Cafe",
      "address":"262 Abercrombie St,Darlington,Redfern New South Wales 2016,Australia",
      "image":"https://s3-media2.fl.yelpcdn.com/bphoto/-K5dz6au1zf_B66JxidXBw/ms.jpg",
      "coordinate":"-33.891449,151.19574",
      "id":"tripod-cafe-redfern",
      "url":"https://www.yelp.com/biz/tripod-cafe-redfern?adjust_creative=pae2zDidec39XntRIintqw&utm_campaign=yelp_api&utm_medium=api_v2_search&utm_source=pae2zDidec39XntRIintqw",
      "categories":[
         {
            "category":"Cafes"
         },
         {
            "category":"Coffee & Tea"
         }
      ]
   }
   ...
]


### GET /account/favourite/recipe/

*Description*
Get a list of recipes which the used marked favourite

*Parameters*
Authorization - a token acquired from the server opun successful login, should be sent to the server within the request header

*Response*
Http 200 - OK - Contains a list of recipe information in json which is in the same format with restaurant listing api endpoint
Or
Http 403 - forbidden - Indicating the Authorization token is missing or incorrect

*Example request*
GET /account/favourite/recipe/
headers = {
    "Authorization": "Token xxx-this-is-a-fake-token-for-exmaple-xxx"
}

*Example response*
[
    {
       "spoonacular_id":"610529",
       "name":"Chinese Vegan PotStickers",
       "image":"https://spoonacular.com/recipeImages/Chinese-Vegan-PotStickers-610529.jpg",
       "url":"https://spoonacular.com/chinese-vegan-potstickers-610529",
       "instructions":"Peel the eggplants, cut into small cubes and then soak the cubes in salted water for around 10 minutes. Transfer out and drain. This will help to reduce the oil absorbed by the eggplants in stir-fry process. In a sauce pan, heat up around 1/2 tablespoon of vegetable cooking oil and then stir fry eggplants with mashed garlic until soft. Transfer out. In a large bowl, mix stir-fried eggplants, mung bean sections, coriander, green onion and shitake mushroom with salt, light soy sauce and Chinese five spice powder. Assemble the potstickers one by one. Brush some oil on a pan; lay the potstickers and saut with medium fire until golden brown. In order to make sure the potstickers are cooked toughly, I would suggest pouring around 1 tablespoon warm water after saut the bottom side to golden brown. The theory is to steam other parts of the potstickers with vapour. Turn the potstickers over from time to time. Transfer out when the water added are evaporated and potstickers become crispy again. Serve immediately or with chili sauce you prefer.",
       "duration":30,
       "ingredients":[
          {
             "name":"garlic cloves",
             "image":"https://spoonacular.com/cdn/ingredients_100x100/garlic.jpg"
          },
          {
             "name":"salt and pepper",
             "image":"https://spoonacular.com/cdn/ingredients_100x100/salt.jpg"
          },
          {
             "name":"ground coriander",
             "image":"https://spoonacular.com/cdn/ingredients_100x100/ground-coriander.jpg"
          },
          {
             "name":"water",
             "image":"https://spoonacular.com/cdn/ingredients_100x100/water.jpg"
          },
          {
             "name":"eggplants",
             "image":"https://spoonacular.com/cdn/ingredients_100x100/eggplant.jpg"
          },
          {
             "name":"five spice powder",
             "image":"https://spoonacular.com/cdn/ingredients_100x100/chinese-five-spice-powder.png"
          },
          {
             "name":"green onion",
             "image":"https://spoonacular.com/cdn/ingredients_100x100/green-onion.jpg"
          },
          {
             "name":"light soy sauce",
             "image":"https://spoonacular.com/cdn/ingredients_100x100/soy-sauce.jpg"
          },
          {
             "name":"mung bean sprouts",
             "image":"https://spoonacular.com/cdn/ingredients_100x100/bean-sprouts.jpg"
          },
          {
             "name":"mushrooms",
             "image":"https://spoonacular.com/cdn/ingredients_100x100/mushrooms.jpg"
          },
          {
             "name":"tamale wrappers",
             "image":"https://spoonacular.com/cdn/ingredients_100x100/corn-husks.jpg"
          },
          {
             "name":"vegetable oil cooking spray",
             "image":"https://spoonacular.com/cdn/ingredients_100x100/cooking-spray.jpg"
          }
       ],
       "vegetarian":true,
       "dairyFree":true,
       "glutenFree":true
    }
   ...
]


### POST /account/facebook/

*Description*
Perform login and/or registration with facebook

*Parameters*
Access token - a string obtainable with facebook login method such as facebook JavaScript sdk

*Response*
Http 200 - OK - Successful login or registration, an access token will be returned like login with email and password
Or
Http 403 - forbidden - Indicating the email address of the authenticating facebook account is already registered with us,
due to security concern, we do not simply link account in this situation, instead, the user may login with email and password first and then login facebook to link.

*Example request*
POST /account/facebook/
data = {
    "access_token": "AVERYLONGSTRINGOBTAINEDFROMFACEBOOK"
}

*Example response*
{
    "key":"01234567890123456789",
}


### Other endpoints under /account/

*A number of endpoints are created by django rest auth library, for API usage, please refer to rest-auth http://django-rest-auth.readthedocs.io/en/latest/api_endpoints.html*

*The '/rest-auth/' endpoints on the documentation for rest-auth is replaced by /account/ in this project*


### GET /

*Description*
No content is in fact served here.

*Parameters*
none

*Response*
Http 418 - I'm a teapot

*Example request*
GET /

*Example response*
{
  "status":418
  "message":"I'm a teapot",
  "detail":"This is an API server, you should not request web pages.",
}