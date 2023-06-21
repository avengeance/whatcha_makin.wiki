# Whatcha Makin

## App Link

[[Render](https://whatchamakin.onrender.com)](#)

## API Documentation

## USER AUTHENTICATION/AUTHORIZATION

### All endpoints that require authentication

All endpoints that require a current user to be logged in.

- Request: endpoints that require authentication
- Error Response: Require authentication

  - Status Code: 401
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Authentication required",
      "statusCode": 401
    }
    ```

### All endpoints that require proper authorization

All endpoints that require authentication and the current user does not have the
correct role(s) or permission(s).

- Request: endpoints that require proper authorization
- Error Response: Require proper authorization

  - Status Code: 403
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Forbidden",
      "statusCode": 403
    }
    ```

### Get the Current User

Returns the information about the current user that is logged in.

- Require Authentication: true
- Request

  - Method: GET
  - URL: /api/session
  - Body: none

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "user": {
        "id": 1,
        "firstName": "John",
        "lastName": "Smith",
        "email": "john.smith@gmail.com",
        "username": "JohnSmith"
      }
    }
    ```

### Log In a User

Logs in a current user with valid credentials and returns the current user's
information.

- Require Authentication: false
- Request

  - Method: POST
  - URL: /api/session
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "email": "john.smith@gmail.com",
      "password": "secret password"
    }
    ```

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "user": {
        "id": 1,
        "firstName": "John",
        "lastName": "Smith",
        "email": "john.smith@gmail.com",
        "username": "JohnSmith"
      }
    }
    ```

- Error Response: Invalid credentials

  - Status Code: 401
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Invalid credentials",
      "statusCode": 401
    }
    ```

- Error response: Body validation errors

  - Status Code: 400
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Validation error",
      "statusCode": 400,
      "errors": {
        "email": "Email is required",
        "password": "Password is required"
      }
    }
    ```

### Sign Up a User

Creates a new user, logs them in as the current user, and returns the current
user's information.

- Require Authentication: false
- Request

  - Method: POST
  - URL: /api/users
    - Headers: 
    ```json
    {
        "Content-Type": "application/json"
    }
    ```
  - Body:

    ```json
    {
      "firstName": "John",
      "lastName": "Smith",
      "email": "john.smith@gmail.com",
      "password": "secret password"
    }
    ```

- Successful Response

  - Status Code: 200
    - Headers: 
    ```json
    {
        "Content-Type": "application/json"
    }
    ```
  - Body:

    ```json
    {
      "id": 1,
      "firstName": "John",
      "lastName": "Smith",
      "email": "john.smith@gmail.com",
      "token": ""
    }
    ```

- Error response: User already exists with the specified email

  - Status Code: 403
    - Headers: 
    ```json
    {
        "Content-Type": "application/json"
    }
    ```
  - Body:

    ```json
    {
      "message": "User already exists",
      "statusCode": 403,
      "errors": {
        "email": "User with that email already exists"
      }
    }
    ```

- Error response: Body validation errors

  - Status Code: 400
    - Headers: 
    ```json
    {
        "Content-Type": "application/json"
    }
    ```
  - Body:

    ```json
    {
      "message": "Validation error",
      "statusCode": 400,
      "errors": {
        "email": "Invalid email",
        "firstName": "First Name is required",
        "lastName": "Last Name is required"
      }
    }
    ```

# Recipe

## View All Recipes

Returns all recipes

- Request
  - Method: GET
  - URL: /api/recipes
  - Body: NONE
- Successful Response
  - Status Code: 200
    - Headers: 
    ```json
    {
        "Content-Type": "application/json"
    }
    ```
  - Body:
   ```json
   {
    "Recipes": [
        {
            "id": 1,
            "ownerId": 1,
            "name": "",
            "ingredients": [],
            "directions": [],
            "time":[
                {
                    "prep_time": 0,
                    "cook_time": 0
                }
            ],
            "previewImage": "",
            "recipeImage": [
                {
                    "id": 1,
                    "img_url": "",
                    "is_preview": false
                }
            ],
            "averageRating": 0,
            "reviews": [
                {
                    "id": 1,
                    "ownerId": 1,
                    "review": "",
                    "star_rating": 0,
                    "createdAt": "",
                    "updatedAt": ""
                }
            ],
            "likes": 0,
            "comments": [
                {
                    "id": 1,
                    "ownerId": 1,
                    "comment": "",
                    "createdAt": "",
                    "updatedAt": "",
                }
            ]
        }
     ]
   }
   ```
## View Recipe Details by ID

Returns the details of a recipe by its ID

- Request
    - Method: GET
    - URL: /recipes/{recipe_id}
    - Body: none
- Successful Response
    - Status Code: 200
    - Headers: 
    ```json
    {
        "Content-Type": "application/json"
    }
    ```
    - Body: 
    ```json
    {
        "id": 1,
        "ownerId": 1,
        "name": "",
        "ingredients": [
            {
                "id": 1,
                "name": "",
                "quantity": "",
                "unit": "",
                "isSeasoning": false
            }
        ],
        "directions": [
            {
                "id": 1,
                "step": "",
            }
        ],
        "time":[
            {
                "prep_time": 0,
                "cook_time": 0
            }
        ],
        "previewImage": "",
        "recipeImage": [
            {
                "id": 1,
                "img_url": "",
                "is_preview": false
            }
        ],
        "averageRating": 0,
        "reviews": [
            {
                "id": 1,
                "ownerId": 1,
                "review": "",
                "star_rating": 0,
                "createdAt": "",
                "updatedAt": ""
            }
        ],
        "likes": 0,
        "comments": [
            {
                "id": 1,
                "ownerId": 1,
                "comment": "",
                "createdAt": "",
                "updatedAt": "",
            }
        ],
        "description": ""
    }
    ```
- Error Response: Couldn't find a recipe with that ID
    - Status Code: 404
    - Headers: 
    ```json
    {
        "Content-Type": "application/json"
    }
    ```
    - Body: 
    ```json
    {
        "message": "Couldn't find a recipe with that ID"
    }
    ```

## View All Recipes by Owner ID

Returns all Recipes by Owner ID

- Request
    - Method: GET
    - URL: api/users/{owner_id}
    - Body: none
- Successful Response
    - Status Code: 200
    - Headers: 
    ```json
    {
        "Content-Type": "application/json"
    }
    ```
    - Body: 
    ```json
    {
        "UserRecipes": [
            {
                "id": 1,
                "ownerId": 1,
                "name": "",
                "ingredients": [
                ],
                "previewImage": {
                    "id": 1,
                    "img_url": "",
                    "is_preview": true
                },
                "averageRating": 0,
                "reviews": [
                    {
                        "id": 1,
                        "ownerId": 1,
                        "review": "",
                        "star_rating": 0,
                        "createdAt": "",
                        "updatedAt": ""
                    }
                ],
                "likes": 0,
                "comments": [
                    {
                        "id": 1,
                        "ownerId": 1,
                        "comment": "",
                        "createdAt": "",
                        "updatedAt": "",
                    }
                ]
            }
        ]
    }
    ```
- Error Response: Couldn't find a User with that ID
    - Status Code: 404
    - Headers: 
    ```json
    {
        "Content-Type": "application/json"
    }
    ```
    - Body: 
    ```json
    {
        "message": "Couldn't find a User with that ID"
    }
    ```

## Create a Recipe

Creates and returns a new Recipe

- Require Authentication: True

- Request
    - Method: POST
    - URL: api/recipes/new
    - Body: 
    ```json
    {
        "name": "",
        "ingredients": [
            {
                "id": 1,
                "name": "",
                "quantity": "",
                "unit": "",
                "isSeasoning": false
            }
        ],
        "directions": [
            {
                "id": 1,
                "step": "",
            }
        ],
        "time":[
            {
                "prep_time": 0,
                "cook_time": 0
            }
        ],
        "previewImage": "",
        "recipeImage": [
            {
                "id": 1,
                "img_url": "",
                "is_preview": false
            }
        ],
        "description": "",
    }
    ```
- Successful Response
    - Status Code: 201
    - Headers: 
    ```json
    {
        "Content-Type": "application/json"
    }
    ```
    - Body: 
    ```json
    {
        "id": 1,
        "ownerId": 1,
        "name": "",
        "ingredients": [
            {
                "id": 1,
                "name": "",
                "quantity": "",
                "unit": "",
                "isSeasoning": false
            }
        ],
        "directions": [
            {
                "id": 1,
                "step": "",
            }
        ],
        "time":[
            {
                "prep_time": 0,
                "cook_time": 0
            }
        ],
        "previewImage": "",
        "recipeImage": [
            {
                "id": 1,
                "img_url": "",
                "is_preview": false
            }
    ],
    "description": "",
    }
    ```
- Error Response: Body validation error
    - Status Code: 400
    - Headers: 
    ```json
    {
        "Content-Type": "application/json"
    }
    ```
    - Body: 
    ```json
    {
        "message": "Body validation error"
    }
    ```


## Update a Recipe

Updates a Recipe by its ID

- Require Authentication: True
- Require Authorization: True
- Request
    - Method: PUT
    - URL: api/recipes/{recipe_id}/edit
    - Body: 
    ```json
    {
        "name": "",
        "ingredients": [
                        {
                "id": 1,
                "name": "",
                "quantity": "",
                "unit": ""
            }
        ],
        "directions": [
            {
                "id": 1,
                "step": "",
            }
        ],
        "time":[
            {
                "prep_time": 0,
                "cook_time": 0
            }
        ],
        "previewImage": "",
        "recipeImage": [
            {
                "id": 1,
                "img_url": "",
                "is_preview": false
            }
        ],
        "description": "",
    }
    ```
- Successful Response
    - Status Code: 200
    - Headers: 
    ```json
    {
        "Content-Type": "application/json"
    }
    ```
    - Body: 
    ```json
    {
        "id": 1,
        "ownerId": 1,
        "name": "",
        "ingredients": [
            {
                "id": 1,
                "name": "",
                "quantity": "",
                "unit": ""
            }
        ],
        "directions": [
            {
                "id": 1,
                "step": "",
            }
        ],
        "time":[
            {
                "prep_time": 0,
                "cook_time": 0
            }
        ],
        "previewImage": "",
        "recipeImage": [
            {
                "id": 1,
                "img_url": "",
                "is_preview": false
            }
        ],
        "description": "",
    }
    ```
- Error Response: Body validation error
    - Status Code: 400
    - Headers: 
    ```json
    {
        "Content-Type": "application/json"
    }
    ```
    - Body: 
    ```json
    {
        "message": "Body validation error"
    }
    ```
- Error Response: Couldn't find a recipe with that ID
    - Status Code: 404
    - Headers: 
    ```json
    {
        "Content-Type": "application/json"
    }
    ```
    - Body: 
    ```json
    {
        "message": "Couldn't find a recipe with that ID"
    }
    ```

## Delete a Recipe

Deletes a Recipe by its ID

- Require Authentication: True
- Require Authorization: True
- Request
    - Method: DELETE
    - URL: api/recipes/{recipe_id}/delete
    - Body: none
- Successful Response
    - Status Code: 200
    - Headers: 
    ```json
    {
        "Content-Type": "application/json"
    }
    ```
    - Body: 
    ```json
    {
        "id": 1,
        "message": "Successfully deleted",
        "statusCode": 200
    }
    ```
- Error Response: Couldn't find a recipe with that ID
    - Status Code: 404
    - Headers: 
    ```json
    {
        "Content-Type": "application/json"
    }
    ```
    - Body: 
    ```json
    {
        "message": "Couldn't find a recipe with that ID"
    }
    ```

# Reviews

## View All Reviews by Recipe ID

Returns all Reviews by Recipe ID

- Request
    - Method: GET
    - URL: api/recipes/{recipe_id}/reviews
    - Body: none
- Successful Response
    - Status Code: 200
    - Headers: 
    ```json
    {
        "Content-Type": "application/json"
    }
    ```
    - Body: 
    ```json
    {
        "Reviews": [
            {
                "id": 1,
                "ownerId": 1,
                "review": "",
                "star_rating": 0,
                "createdAt": "",
                "updatedAt": ""
            }
        ]
    }
    ```

## Create a Review

Creates and returns a new Review

- Require Authentication: True

- Request
    - Method: POST
    - URL: api/recipes/{recipe_id}/reviews/new
    - Body: 
    ```json
    {
        "ownerId": 1,
        "recipeId": 1,
        "review": "",
        "star_rating": 0
    }
    ```
- Successful Response
    - Status Code: 201
    - Headers: 
    ```json
    {
        "Content-Type": "application/json"
    }
    ```
    - Body: 
    ```json
    {
        "id": 1,
        "ownerId": 1,
        "recipeId": 1,
        "review": "",
        "star_rating": 0,
        "createdAt": "",
        "updatedAt": ""
    }
    ```
- Error Response: Body validation error
    - Status Code: 400
    - Headers: 
    ```json
    {
        "Content-Type": "application/json"
    }
    ```
    - Body: 
    ```json
    {
        "message": "Body validation error"
    }
    ```

## Update a Review

Updates and returns an exisiting Review for a Recipe

- Require Authentication: True
- Require Authorization: True
- Request
    - Method: PUT
    - URL: api/recipes/{recipe_id}/reviews/{review_id}
    - Body: 
    ```json
    {
        "ownerId": 1,
        "recipeId": 1,
        "review": "",
        "star_rating": 0
    }
    ```
- Successful Response
    - Status Code: 200
    - Headers: 
    ```json
    {
        "Content-Type": "application/json"
    }
    ```
    - Body: 
    ```json
    {
        "id": 1,
        "ownerId": 1,
        "recipeId": 1,
        "review": "",
        "star_rating": 0,
        "createdAt": "",
        "updatedAt": ""
    }
    ```
- Error Response: Body validation error
    - Status Code: 400
    - Headers: 
    ```json
    {
        "Content-Type": "application/json"
    }
    ```
    - Body: 
    ```json
    {
        "message": "Body validation error"
    }
    ```
- Error Response: Couldn't find a review with that ID
    - Status Code: 404
    - Headers: 
    ```json
    {
        "Content-Type": "application/json"
    }
    ```
    - Body: 
    ```json
    {
        "message": "Couldn't find a review with that ID"
    }
    ```

## Delete a Review

Deletes a Review by its ID

- Require Authentication: True
- Require Authorization: True
- Request
    - Method: DELETE
    - URL: api/recipes/{recipe_id}/reviews/{review_id}/delete
    - Body: none
- Successful Response
    - Status Code: 200
    - Headers: 
    ```json
    {
        "Content-Type": "application/json"
    }
    ```
    - Body: 
    ```json
    {
        "id": 1,
        "message": "Successfully deleted",
        "statusCode": 200
    }
    ```
- Error Response: Couldn't find a review with that ID
    - Status Code: 404
    - Headers: 
    ```json
    {
        "Content-Type": "application/json"
    }
    ```
    - Body: 
    ```json
    {
        "message": "Couldn't find a review with that ID"
    }
    ```

# Likes

## View Likes By Recipe ID

Returns all Likes by Recipe ID

- Request
    - Method: GET
    - URL: api/recipes/{recipe_id}/likes
    - Body: none
- Successful Response
    - Status Code: 200
    - Headers: 
    ```json
    {
        "Content-Type": "application/json"
    }
    ```
    - Body: 
    ```json
    {
        "Likes": [
            {
                "id": 1,
                "ownerId": 1,
                "recipeId": 1,
                "createdAt": "",
                "updatedAt": ""
            }
        ]
    }
    ```
- Error Response: Couldn't find a recipe with that ID
    - Status Code: 404
    - Headers: 
    ```json
    {
        "Content-Type": "application/json"
    }
    ```
    - Body: 
    ```json
    {
        "message": "Couldn't find a recipe with that ID"
    }
    ```

## Create a Like

Creates and returns a new Like

- Require Authentication: True
- Request
    - Method: POST
    - URL: api/recipes/{recipe_id}/likes/new
    - Body: 
    ```json
    {
        "id": 1,
        "ownerId": 1,
        "recipeId": 1
    }
    ```
- Successful Response
    - Status Code: 201
    - Headers: 
    ```json
    {
        "Content-Type": "application/json"
    }
    ```
    - Body: 
    ```json
    {
        "id": 1,
        "ownerId": 1,
        "recipeId": 1,
        "createdAt": "",
        "updatedAt": ""
    }
    ```
- Error Response: Recipe with the specified ID does not exist
    - Status Code: 404
    - Headers: 
    ```json
    {
        "Content-Type": "application/json"
    }
    ```
    - Body: 
    ```json
    {
        "message": "Recipe with the specified ID does not exist"
    }
    ```

## Delete a Like

Deletes a Like by its ID

- Require Authentication: True
- Require Authorization: True
- Request
    - Method: DELETE
    - URL: api/recipes/{recipe_id}/likes/{like_id}/delete
    - Body: none
- Successful Response
    - Status Code: 200
    - Headers: 
    ```json
    {
        "Content-Type": "application/json"
    }
    ```
    - Body: 
    ```json
    {
        "id": 1,
        "message": "Successfully deleted",
        "statusCode": 200
    }
    ```
- Error Response: Couldn't find a like with that ID
    - Status Code: 404
    - Headers: 
    ```json
    {
        "Content-Type": "application/json"
    }
    ```
    - Body: 
    ```json
    {
        "message": "Couldn't find a like with that ID"
    }
    ```

# Comments

## View Comments By Recipe ID

Returns all Comments by Recipe ID

- Request
    - Method: GET
    - URL: api/recipes/{recipe_id}/comments
    - Body: none
- Successful Response
    - Status Code: 200
    - Headers: 
    ```json
    {
        "Content-Type": "application/json"
    }
    ```
    - Body: 
    ```json
    {
        "Comments": [
            {
                "id": 1,
                "ownerId": 1,
                "recipeId": 1,
                "comment": "",
                "createdAt": "",
                "updatedAt": ""
            }
        ]
    }
    ```
- Error Response: Couldn't find a recipe with that ID
    - Status Code: 404
    - Headers: 
    ```json
    {
        "Content-Type": "application/json"
    }
    ```
    - Body:
    ```json
    {
        "message": "Couldn't find a recipe with that ID",
        "statusCode": 404
    }
    ```

## Create a Comment

Creates and returns a new Comment

- Require Authentication: True
- Request
    - Method: POST
    - URL: api/recipes/{recipe_id}/comments/new
    - Body: 
    ```json
    {
        "id": 1,
        "ownerId": 1,
        "recipeId": 1,
        "comment": ""
    }
    ```
- Successful Response
    - Status Code: 201
    - Headers: 
    ```json
    {
        "Content-Type": "application/json"
    }
    ```
    - Body: 
    ```json
    {
        "id": 1,
        "ownerId": 1,
        "recipeId": 1,
        "comment": "",
        "createdAt": "",
        "updatedAt": ""
    }
    ```
- Error Response: Recipe with the specified ID does not exist
    - Status Code: 404
    - Headers: 
    ```json
    {
        "Content-Type": "application/json"
    }
    ```
    - Body: 
    ```json
    {
        "message": "Recipe with the specified ID does not exist",
        "statusCode": 404
    }
    ```

## Delete a Comment

Deletes a Comment by its ID

- Require Authentication: True
- Require Authorization: True
- Request
    - Method: DELETE
    - URL: api/recipes/{recipe_id}/comments/{comment_id}/delete
    - Body: none
- Successful Response
    - Status Code: 200
    - Headers: 
    ```json
    {
        "Content-Type": "application/json"
    }
    ```
    - Body: 
    ```json
    {
        "id": 1,
        "message": "Successfully deleted",
        "statusCode": 200
    }
    ```
- Error Response: Couldn't find a recipe with that ID
    - Status Code: 404
    - Headers: 
    ```json
    {
        "Content-Type": "application/json"
    }
    ```
    - Body: 
    ```json
    {
        "message": "Couldn't find a recipe with that ID",
        "statusCode": 404
    }
    ```
