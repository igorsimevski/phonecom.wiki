Changes:

## List Accounts

*Before*
<pre>
"responses": {
  "200": {
    "description": "OK",
    "schema": {
      "$ref": "#/definitions/ListAccounts<b>Full</b>"
    }
  },
  "401": {
    "$ref": "#/responses/response401"
  }
}
</pre>

*After*
<pre>
"responses": {
  "200": {
    "description": "OK",
    "schema": {
      "$ref": "#/definitions/ListAccounts"
    }
  },
  "401": {
    "$ref": "#/responses/response401"
  }
}
</pre>