# API Documentation

The API is a work in progress and far from complete. Use at your own risk. Most of these endpoints don't work yet anyway.
## Tokens

Token generation and authentication is handled by [JetStream](https://jetstream.laravel.com/1.x/features/api.html). Once enabled, users can create their own tokens on the "API Tokens" page, which is located in the top right dropdown menu.

## Endpoints

This page details the API end points and gives examples for how to call them. All end points are authenticated.

## V1.0

### /api/v1/item/store
* Usage: Stores an item in the database
* Method: POST
* Example: 
```bash 
curl -H "Accept: application/json" -H "Authorization: Bearer XXX" -X POST https://{server}/api/v1/item/create
```
* Expected Input: 
```json
{
  "name": "This is the item name", 
  "url": "https://google.com", 
  "description": "A brief (under 255 characters) description"
}
```
* Expected Response: 
```json
{
  "message": "Item Added"
}
```
* Notes: URL and Description are optional

### /api/v1/item/info
* Usage: Gets all public information about a specific item from
* Method: GET
* Example: 
```bash 
curl -H "Accept: application/json" -H "Authorization: Bearer XXX" -X POST https://{server}/api/v1/item/info?id=<ITEM_ID>
```
* Expected Input:
```json
{
  "id": "<ITEM_ID>"
}
```
* Expected Response:
```json
{
  "id": "<ITEM_ID>",
  "name": "<ITEM_NAME>",
  "description": "<ITEM_DESCRIPTION>",
  "url": "<ITEM_URL>",
  "owner_id": "<ID_OF_OWNER>",
  "claimed": true|false,
  "claimant_id": "<ID_OF_CLAIMANT>",
  "image_url": <IMAGE_URL>,
  "created_at": "<DATE_CREATED>",
  "updated_at": "<DATE_UPDATED>",
  "deleted_at": "<DATE_DELETED>",
  "purchased": true|false,
  "priority": "<PRIORITY_LEVEL>",
}
```
* Notes:Priority, image_url not currently used.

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