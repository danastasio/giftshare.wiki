# API Documentation

The API is a work in progress and far from complete. Use at your own risk. Most of these endpoints don't work yet anyway.
## Tokens

Token generation and authentication is handled by [JetStream](https://jetstream.laravel.com/1.x/features/api.html). Once enabled, users can create their own tokens on the "API Tokens" page, which is located in the top right dropdown menu.

## Endpoints

This page details the API end points and gives examples for how to call them. All end points are authenticated.

## V1.0

### /api/v1/hello
* Example: ```curl -H "Accept: application/json" -H "Authorization: Bearer XXX" -X POST https://{server}/api/v1/hello```
* Expected Input: none
* Expected Response: ```"{'message': 'hello'}"```
* Notes: Good for testing token authentication.

### /api/v1/item/create
* Example: ```curl -H "Accept: application/json" -H "Authorization: Bearer XXX" -X POST https://{server}/api/v1/item/create```
* Expected Input:
* Expected Response:
* Notes:

### /api/v1/item/read
* Example: ```curl -H "Accept: application/json" -H "Authorization: Bearer XXX" -X POST https://{server}/api/v1/item/read```
* Expected Input:
* Expected Response:
* Notes:

### /api/v1/item/update
* Example: ```curl -H "Accept: application/json" -H "Authorization: Bearer XXX" -X POST https://{server}/api/v1/item/update```
* Expected Input:
* Expected Response:
* Notes:

### /api/v1/item/delete
* Example: ```curl -H "Accept: application/json" -H "Authorization: Bearer XXX" -X POST https://{server}/api/v1/item/delete```
* Expected Input:
* Expected Response:
* Notes:

### /api/v1/item/claim
* Example: ```curl -H "Accept: application/json" -H "Authorization: Bearer XXX" -X POST https://{server}/api/v1/item/claim```
* Expected Input:
* Expected Response:
* Notes:

### /api/v1/item/unclaim
* Example: ```curl -H "Accept: application/json" -H "Authorization: Bearer XXX" -X POST https://{server}/api/v1/item/unclaim```
* Expected Input:
* Expected Response:
* Notes:

### /api/v1/share/create
* Example: ```curl -H "Accept: application/json" -H "Authorization: Bearer XXX" -X POST https://{server}/api/v1/share/create```
* Expected Input:
* Expected Response:
* Notes:

### /api/v1/share/delete
* Example: ```curl -H "Accept: application/json" -H "Authorization: Bearer XXX" -X POST https://{server}/api/v1/share/delete```
* Expected Input:
* Expected Response:
* Notes: