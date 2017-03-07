Changes:

|Before|After|
|------|-----|
|List Accounts
```
<ul><li>"responses": {</ul></li>
  "200": {
    "description": "OK",
    "schema": {
      "$ref": "#/definitions/ListAccountsFull"
    }
  },
  "401": {
    "$ref": "#/responses/response401"
  }
},
```
|
List Accounts

```"responses": {
  "200": {
    "description": "OK",
    "schema": {
      "$ref": "#/definitions/ListAccounts"
    }
  },
  "401": {
    "$ref": "#/responses/response401"
  }
},
```
|