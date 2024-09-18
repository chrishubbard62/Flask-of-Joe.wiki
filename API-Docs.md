
# Flask of Joe

## Database Schema Design

## API Documentation

## USER AUTHENTICATION/AUTHORIZATION

### All endpoints that require authentication

All endpoints that require a current user to be logged in.

* Request: endpoints that require authentication
* Error Response: Require authentication
  * Status Code: 401
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Authentication required"
    }
    ```

### All endpoints that require proper authorization

All endpoints that require authentication and the current user does not have the
correct role(s) or permission(s).

* Request: endpoints that require proper authorization
* Error Response: Require proper authorization
  * Status Code: 403
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Forbidden"
    }
    ```

### Get the Current User

Returns the information about the current user that is logged in.

* Require Authentication: false
* Request
  * Method: GET
  * Route path: /api/session
  * Body: none

* Successful Response when there is a logged in user
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "user": {
        "id": 1,
        "firstName": "John",
        "lastName": "Smith",
        "email": "john.smith@gmail.com",
      }
    }
    ```

* Successful Response when there is no logged in user
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "user": null
    }
    ```

### Log In a User

Logs in a current user with valid credentials and returns the current user's
information.

* Require Authentication: false
* Request
  * Method: POST
  * Route path: /api/session
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "credential": "john.smith@gmail.com",
      "password": "secret password"
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "user": {
        "id": 1,
        "firstName": "John",
        "lastName": "Smith",
        "email": "john.smith@gmail.com",
      }
    }
    ```

* Error Response: Invalid credentials
  * Status Code: 401
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Invalid credentials"
    }
    ```

* Error response: Body validation errors
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Bad Request",
      "errors": {
        "credential": "Email is required",
        "password": "Password is required"
      }
    }
    ```

### Sign Up a User

Creates a new user, logs them in as the current user, and returns the current
user's information.

* Require Authentication: false
* Request
  * Method: POST
  * Route path: /api/users
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "firstName": "John",
      "lastName": "Smith",
      "email": "john.smith@gmail.com",
      "password": "secret password"
    }
    ```

* Successful Response
  * Status Code: 201
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "user": {
        "id": 1,
        "firstName": "John",
        "lastName": "Smith",
        "email": "john.smith@gmail.com",
      }
    }
    ```

* Error response: User already exists with the specified email
  * Status Code: 500
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "User already exists",
      "errors": {
        "email": "User with that email already exists",
      }
    }
    ```

* Error response: Body validation errors
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Bad Request",
      "errors": {
        "email": "Invalid email",
        "firstName": "First Name is required",
        "lastName": "Last Name is required"
      }
    }
    ```

## Coffee

### Get all Coffee

Return all Coffee

* Require Authentication: false
* Request
  * Method: GET
  * Route path: /api/coffee
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "Coffee": [
        {
          "id": 1,
          "ownerId": 1,
          "name": "Ritual Roast",
          "price": 17.99,
          "description": "notes of lavender",
          "roast": "light",
          "region": "Costa-Rica",
          "coffeeImages": [
            {
              "id": 1,
              "url": "image url",
              "preview": true
            },
            {
              "id": 1,
              "url": "image url",
              "preview": false
            }
          ]
        }
      ]
    }
    ```

### Get all coffee sold by the current user

Returns all the coffee sold by the current user.

* Require Authentication: true
* Request
  * Method: GET
  * Route path: /api/coffee/current
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "Coffee": [
        {
          "id": 1,
          "ownerId": 1,
          "name": "Ritual Roast",
          "price": 17.99,
          "description": "notes of lavender",
          "roast": "light",
          "region": "Costa-Rica",
          "coffeeImages": [
            {
              "id": 1,
              "url": "image url",
              "preview": true
            },
            {
              "id": 1,
              "url": "image url",
              "preview": false
            }
          ]
        }
      ]
    }
    ```

### Get coffee details by id

Returns details for a specific coffee by id

* Require Authentication: false
* Request
  * Method: GET
  * Route path: /api/coffee/:coffeeId
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 1,
      "ownerId": 1,
      "name": "Chris",
      "price": 17.99,
      "description": "notes of lavender",
      "roast": "light",
      "region": "Costa-Rica",
      "coffeeImages": [
        {
          "id": 1,
          "url": "image url",
          "preview": true
        },
        {
          "id": 1,
          "url": "image url",
          "preview": false
        }
      ],
      "Seller": {
        "id": 1,
        "firstName": "Chris",
        "lastName": "Hubbard"
      }

    }
    ```

* Error response: Couldn't find Coffee with that id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Coffee does not exist"
    }
    ```

### Create a new Coffee

Creates and returns a new coffee product.

* Require Authentication: true
* Request
  * Method: POST
  * Route path: /api/coffees
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "name": "Ritual Coffee",
      "price": 17.99,
      "description": "note of lavender",
      "roast": "light",
      "region": "Costa-Rica"
    }
    ```

* Successful Response
  * Status Code: 201
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 1,
      "sellerId": 1,
      "name": "Ritual Coffee",
      "price": 17.99,
      "description": "note of lavender",
      "roast": "light",
      "region": "Costa-Rica",
      "createdAt": "2024-11-19 20:39:36",
      "updatedAt": "2024-11-19 20:39:36"
    }
    ```

* Error Response: Body validation errors
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Bad Request",
      "errors": {
        "name": "Coffee name is required",
        "price": "Price is required",
        "description": "Description is required",
        "roast": "Type of Roast is required",
        "region": "Region is required",
      }
    }
    ```

### Edit a Coffee

Updates and returns an existing coffee.

* Require Authentication: true
* Require proper authorization: Coffee must belong to the current user
* Request
  * Method: PUT
  * Route path: /api/coffee/:coffeeId
  * Headers:
  * Content-Type: application/json
  * Body:

    ```json
    {
      "name": "Ritual Coffee",
      "price": 17.99,
      "description": "note of lavender",
      "roast": "light",
      "region": "Costa-Rica"
    }
    ```

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 1,
      "ownerId": 1,
      "name": "Ritual Coffee",
      "price": 17.99,
      "description": "note of lavender",
      "roast": "light",
      "region": "Costa-Rica",
      "createdAt": "2024-11-19 20:39:36",
      "updatedAt": "2024-11-20 10:06:40"
    }
    ```

* Error Response: Body validation errors
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Bad Request",
      "errors": {
        "name": "Coffee name is required",
        "price": "Price is required",
        "description": "Description is required",
        "roast": "Type of Roast is required",
        "region": "Region is required"
      }
    }
    ```

* Error response: Couldn't find a Coffee at that id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Coffee couldn't be found"
    }
    ```

### Delete a Coffee

Deletes an existing Coffee listing

* Require Authentication: true
* Require proper authorization: Coffee must belong to the current user
* Request
  * Method: DELETE
  * Route path: /api/coffees/:coffeeId
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Successfully deleted"
    }
    ```

* Error response: Couldn't a Coffee at that id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Coffee couldn't be found"
    }
    ```

## REVIEWS

### Get all Reviews by a Coffee's id

Returns all the reviews that belong to a coffee specified by id.

* Require Authentication: false
* Request
  * Method: GET
  * Route path: /api/coffee/:coffeeId/reviews
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "Reviews": [
        {
          "id": 1,
          "userId": 1,
          "coffeeId": 1,
          "review": "This was an awesome coffee",
          "stars": 5,
          "img": "img url",
          "createdAt": "2021-11-19 20:39:36",
          "updatedAt": "2021-11-19 20:39:36" ,
          "User": {
            "id": 1,
            "firstName": "John",
            "lastName": "Smith"
          },
        }
      ]
    }
    ```

* Error response: Couldn't find a coffee with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Coffee couldn't be found"
    }
    ```

### Create a Review for a Coffee based on the coffee's id

Create and return a new review for a coffee specified by id.

* Require Authentication: true
* Request
  * Method: POST
  * Route path: /api/coffees/:coffeeId/reviews
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "review": "This was an awesome coffee!",
      "stars": 5,
      "img": "img url"
    }
    ```

* Successful Response
  * Status Code: 201
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 1,
      "userId": 1,
      "coffeeId": 1,
      "review": "This was an awesome coffee!",
      "stars": 5,
      "img": "img url",
      "createdAt": "2021-11-19 20:39:36",
      "updatedAt": "2021-11-19 20:39:36"
    }
    ```

* Error Response: Body validation errors
  * Status Code: 400
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Bad Request",
      "errors": {
        "review": "Review text is required",
        "stars": "Stars must be an integer from 1 to 5",
      }
    }
    ```

* Error response: Couldn't find a Coffee with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Coffee couldn't be found"
    }
    ```


* Error response: Review from the current user already exists for the Coffee (??not sure have or not??)
  * Status Code: 500
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "User already has a review for this coffee"
    }
    ```


### Delete a Review

Delete an existing review.

* Require Authentication: true
* Require proper authorization: Review must belong to the current user
* Request
  * Method: DELETE
  * Route path: /api/reviews/:reviewId
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Successfully deleted"
    }
    ```

* Error response: Couldn't find a Review with the specified id
  * Status Code: 404
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Review couldn't be found"
    }
    ```

  ## favorites

### get all favorites of a user
Returns all the favorites of the current user

* Required Authentication: True
* Request
  * Method: Get
  * URL: /api/favorites
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
        "Favorites": [
            {
                "id": 1,
                "userId": 1,
                "coffeeId": 1,
            },
            {
                "id": 2,
                "userId": 2,
                "coffeeId": 2,
            }
        ]
    }
    ```


### add an item to favorites

add an item to favorites page

* Require Authentication: True
* Request
  * Method: POST
  * URL: /api/favorites
  * Body:

    ```json
    {
        "userId": 1,
        "productId": 1
    }
    ```
* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 1,
      "userId": 1,
      "productId": 1
    }
    ```

### delete one from favorites

Deletes a favorite from favorites.

* Require Authentication: true
* Require proper authorization: Favorite must belong to the current user
* Request
  * Method: DELETE
  * URL: /api/favorites
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Successfully deleted"
    }
    ```

## coffee images

### add image

add an image to a coffee product

* Require Authentication: True
* Require proper authorization: Coffee product must belong to the current user
* Request
  * Method: POST
  * URL: /api/coffee-images
  * Body:

    ```json
    {
        "coffeeId": 1,
        "url": "www.example.com"
    }
    ```
* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 1,
      "coffeeId": 1,
      "url": "www.example.com"
    }
    ```
### get coffee image

Returns the images of the current coffee product.

* Require Authentication: true
* Request
  * Method: GET
  * URL: /api/coffee-images
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "id": 1,
      "coffeeId": 1,
      "url": "www.example.com"
    }
    ```
### delete image

Deletes an existing image.

* Require Authentication: true
* Require proper authorization: review image must belong to the current user
* Request
  * Method: DELETE
  * URL: /api/coffee-images
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "message": "Successfully deleted"
    }
    ```


## Cart

### Get the current user's Cart Items

Return all the items in current user's cart.

* Require Authentication: true
* Request
  * Method: GET
  * Route path: /api/cart/:cartId
  * Body: none

* Successful Response
  * Status Code: 200
  * Headers:
    * Content-Type: application/json
  * Body:

    ```json
    {
      "cartId": 1,
      "userId": 1,
      "CartItems": [
        {
          "id": 1,
          "coffeeId": 1,
          "quantity": 1000
        }
      ]
    }
    ```
### Creation of a the cart happens when the user signs up and when a cart is checked out

### Create a cart Item

Create and add an item to an existing cart

* Require Authentication: true
* Request
  * Method: POST
  * Route path: /api/cart/:cartId
  * Body :
    ```json
    {
      "coffeeId": 1,
      "quantity": 100
    }

    ```
* Successful Response
  * Status Code: 201
  * Headers:
    * Content-Type: application/json
  * Body:
    ```json
    {
      "cartId": 1,
      "userId": 1,
      "CartItems": [
        {
          "id": 1,
          "coffeeId": 1,
          "quantity": 1000
        }
      ]
    }
    ```

### Delete a cart Item

Remove an item from an existing cart

* Require Authentication: true
* Request
  * Method: DELETE
