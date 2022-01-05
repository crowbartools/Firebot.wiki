## Table Of Contents
- [Overview](#overview)
- [Endpoints](#endpoints)
  * [**/status** `GET`](#status-get)
  * Effects
    * [**/effects** `GET`](#effects-get)
    * [**/effects** `POST`](#effects-post)
    * [**/effects/:effect** `GET`](#effectseffect-get)
    * [**/effects/:effect/triggers** `GET`](#effectseffecttriggers-get)
    * [**/effects/:effect/dependencies** `GET`](#effectseffectdependencies-get)
    * [**/effects/preset/:presetListId** `POST/GET`](#effectspresetpresetlistid-postget)
  * Custom Variables
    * [**/custom-variables** `GET`](#custom-variables-get)
    * [**/custom-variables/:variableName** `POST/GET`](#custom-variablesvariablename-postget)
  * Currency
    * [**/currency** `GET`](#currency-get)
    * [**/currency/:currencyName** `GET`](#currencycurrencyname-get)
    * [**/viewers/:userId/currency** `GET`](#viewersuseridcurrency-get)
    * [**/viewers/:userId/currency/:currencyId** `POST/GET`](#viewersuseridcurrencycurrencyid-postget)

# Overview
Firebot hosts a local API that developers can use to get data from Firebot or tell it to run effects.
* The API is hosted on port **7472**. All endpoints have the root **http://localhost:7472/api/v1**
* All responses are in JSON.
* Don't forget that Firebot must be running for the API to be available.

# Endpoints

## **/status** `GET` 
### Description
Get the connection status of Twitch Chat
### Params
#### URL
None
#### Query
None
### Example Response
```json
{
   "connections": {
        "chat": true
    }
}
```

## **/effects** `GET`
### Description
Get a list of Firebot effects
### Params
#### URL
None
#### Query
* **trigger=[triggerType]** - Filter to effects that support the given trigger
* **dependency=[dependencyType]** - Filter to effects that require the given dependency
* **onlynames=true** - Return an array of effect names instead of the full effect objects
### Example Response
> Note: Example only contains one effect in the list to keep it short. Actual response has a longer list.
```json
[  
    {
        "id": "firebot:chat",
        "name": "Chat",
        "description": "Send a chat message.",
        "icon": "fad fa-comment-lines",
        "categories": [
            "common",
            "chat based"
        ],
        "dependencies": [
            "chat"
        ],
        "triggers": {
            "command": true,
            "custom_script": true,
            "api": true,
            "event": true,
            "hotkey": true,
            "timer": true,
            "counter": true,
            "preset": true,
            "manual": true
        }
    },
]
```

## **/effects** `POST`
### Description
Run a list of effects
### Params
#### URL
None
#### Query
None
### Body (application/json data type)
```javascript
{
    "effects": {
        "queue": null,
        "list": [
            {
                "type": "firebot:chat",
                "chatter": "Streamer",
                "message": "Test chat message"
            }
        ]
    },
    "triggerData": {
        "username": "ebiggz"
    }
}
```
* **effects.list** - A list of effects that you want Firebot to run.
* **effects.queue** - *Optional* (string | null) The id of the effect queue that these effects should be placed in
* **triggerData** - *Optional* An object containing trigger data used for certain effects (such as Chat)
### Example Response
```json
{
    "status": "success"
}
```

## **/effects/:effect** `GET`
### Description
Get info on a particular effect.
### Params
#### URL
* **effect** - Either the effect name or id.
#### Query
None
### Example Response
```json
{
    "id": "firebot:chat",
    "name": "Chat",
    "description": "Send a chat message.",
    "icon": "fad fa-comment-lines",
    "categories": [
        "common",
        "chat based"
    ],
    "dependencies": [
        "chat"
    ],
    "triggers": {
        "command": true,
        "custom_script": true,
        "api": true,
        "event": true,
        "hotkey": true,
        "timer": true,
        "counter": true,
        "preset": true,
        "manual": true
    }
},
``` 
## **/effects/:effect/triggers** `GET`
### Description
Get the accepted triggers for an effect
### Params
#### URL
* **effect** - Either the effect name or id.
#### Query
None
### Example Response
```json
[  
    "chat",         
    "custom_script",
    "api"
]
```
## **/effects/:effect/dependencies** `GET`
### Description
Get the dependencies for an effect
### Params
#### URL
* **effect** - Either the effect name or id.
#### Query
None
### Example Response
```json
[  
    "chat"
]
```

## **/effects/preset/:presetListId** `POST`/`GET`
### Description
Run a preset effect list
### Params
#### URL
* **presetListId** - The id of the preset effect list
#### Query
None
### Body
```json
{
    "args": {
        "argName1": "argValue1",
        "argName2": "argValue2"
    }
}
```
### Example Response
```json
{
    "status": "success"
}
```

## **/custom-variables** `GET`
### Description
Returns an object of objects containing the ttl and value of all custom variables.
### Params
#### URL
None
#### Query
None
### Example Response
```json
{
    "variableName": {
        "t": 0,
        "v": "custom variable value"
    }
}
```

## **/custom-variables/:variableName** `POST`/`GET`
### Description
Returns an object with the ttl and the value of the given custom variable, or creates/updates a custom variable by name.
### Params
#### URL
* **variableName** - The name of the custom variable
#### Query
None
### Body
```json
{
    "ttl": 0,
    "data": "custom variable value"
}
```
### Example GET Response
```json
{
    "t": 0,
    "v": "custom variable value"
}
```
## **/currency** `GET`
### Description
Returns an object of currency configs.
### Params
#### URL
None
#### Query
None
### Example Response
```json
{
    "b9e4b340-6e43-11ec-9034-855cfccea1fc": {
        "id": "b9e4b340-6e43-11ec-9034-855cfccea1fc",
        "name": "Points",
        "active": true,
        "payout": 5,
        "interval": 5,
        "limit": 0,
        "transfer": "Allow",
        "bonus": {},
        "$$hashKey": "object:12345"
    }
}
```

## **/currency/:currencyName** `GET`
### Description
Returns a currency config for the given currency name.
### Params
#### URL
* **currencyName** - The name of the currency
#### Query
None
### Example Response
```json
{
    "id": "b9e4b340-6e43-11ec-9034-855cfccea1fc",
    "name": "Points",
    "active": true,
    "payout": 5,
    "interval": 5,
    "limit": 0,
    "transfer": "Allow",
    "bonus": {}
}
```

## **/viewers/:userId/currency** `GET`
### Description
Returns key value pairs for all currency values a user has, where the key is the currency id and value is the amount.
### Params
#### URL
None
#### Query
* **username** (optional) - Set to `true` to make Firebot tread `:userId` as a username instead.
### Example Response
```json
{
    "1d563320-47a0-11eb-bf90-3ff408e1e682": 0,
    "b9e4b340-6e43-11ec-9034-855cfccea1fc": 0
}
```

## **/viewers/:userId/currency/:currencyId** `POST/GET`
### Description
Returns the currency amount for the given currency id or updates the currency for the user with the given amount.
### Params
#### URL
None
#### Query
* **username** (optional) - Set to `true` to make Firebot tread `:userId` as a username instead.
### Body
> `setAmount` is optional (true by default), and will override the user's currency with the supplied value instead of trying to add it.
```json
{
    "amount": 5,
    "setAmount": true
```
### Example GET Response
```json
0
```