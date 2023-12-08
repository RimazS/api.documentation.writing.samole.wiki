This is the technical writing portfolio of Rimmmmmaz

# Samples Stripe API Documentation
## Introduction

-> What is Stripe; What's the API all about; Use this API for … finance management of online stores...
## How to connect to Stripe API
… to connect to Stripe API, you need to use https://api.stripe.com base URL.
You also need to register for an account on Stripe.com to be able to access.

## How to authenticate to stripe API 
go there... do that... Obtain the API key
Strip API supports the following types of authentication:
- Bearer token ...
give an example how it may look like: 
Authorization: bearer sk_test_iuhfiuehfjewhfjhefhjehf743r8yh3ygfu43h87tyt9u84yg984gy9848tyfg98

## Request & Responses of stripe API
what is the request you can use ...
what can you expect as a response ...
200 ok ...
400 bad request

## functionality 
what can you do using the stripe API

As a developer using the stripe API you can:
- check balance on credit card
- ... 

### Balance
You can use the balance request to find out what the amount available in credit card ...

`GET` operation is only possible for this request
End-point for this operation :
 
 `{{baseUrl}}/v1/balance`

#### Responses
Response will return standard codes:

response code `200: OK`

{
    "object": "balance",
    "available": [
        {
            "amount": 0,
            "currency": "aed",
            "source_types": {
                "card": 0
            }
        }
    ],
    "livemode": false,
    "pending": [
        {
            "amount": 0,
            "currency": "aed",
            "source_types": {
                "card": 0
            }
        }
    ]
}


#### Parameters 
`pramater1` : this is when you should use it; type; optional/mandatory; do we have prefixed values; enter an example...

 