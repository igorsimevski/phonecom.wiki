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


## List Applications

*Before*
<pre>
"responses": {
  "200": {
    "description": "OK",
    "schema": {
      "$ref": "#/definitions/ListApplications<b>Full</b>"
    }
  },
  "401": {
    "$ref": "#/responses/response401"
  },
  "403": {
    "$ref": "#/responses/response403"
  }
}
</pre>

*After*
<pre>
"responses": {
  "200": {
    "description": "OK",
    "schema": {
      "$ref": "#/definitions/ListApplications"
    }
  },
  "401": {
    "$ref": "#/responses/response401"
  },
  "403": {
    "$ref": "#/responses/response403"
  }
}
</pre>


## Get call logs (List method)

*Before*
<pre>
"responses": {
  "200": {
    "description": "OK",
    "schema": {
      "$ref": "#/definitions/ListCallLogs<b>Full</b>"
    }
  },
  "401": {
    "$ref": "#/responses/response401"
  },
  "403": {
    "$ref": "#/responses/response403"
  }
}
</pre>

*After*
<pre>
"responses": {
  "200": {
    "description": "OK",
    "schema": {
      "$ref": "#/definitions/ListCallLogs"
    }
  },
  "401": {
    "$ref": "#/responses/response401"
  },
  "403": {
    "$ref": "#/responses/response403"
  }
}
</pre>

*Before* `"description": "See Call Logs for more detail."`
*After* `"description": "Fetch a list of call logs associated with your account."`