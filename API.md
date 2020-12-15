# API Documentation

## Tokens

Token generation and authentication is handled by [JetStream](https://jetstream.laravel.com/1.x/features/api.html). Once enabled, users can create their own tokens on the "API Tokens" page, which is located in the top right dropdown menu.

## Endpoints

This page details the API end points and gives examples for how to call them. All end points are authenticated.

## V1.0

### /api/v1/hello
 - Example: ```curl -H "Accept: application/json" -H "Authorization: Bearer XXX" -X POST https://{server}/api/v1/hello```
 - Expected Response: ```"{'message': 'hello'}"```

