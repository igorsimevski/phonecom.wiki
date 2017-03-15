Changes

## In paths

In `/accounts/{account_id}/calls` > `post`  

*Before* 
<pre>
"operationId": "create-account-call<b><i>s</i></b>"
</pre>

*After*
<pre>
"operationId": "create-account-call"
</pre>

<hr>

*Added:*
<pre>
"/accounts/{account_id}/call-logs/{call_id}": {
  "get": {
    "tags": [
      "call-logs"
    ],
    "summary": "Show details of an individual Call Log entry",
    "description": "See Call Logs for more detail.",
    "operationId": "get-account-call-logs",
    "consumes": [
      "application/json"
    ],
    "produces": [
      "application/json"
    ],
    "parameters": [
      {
        "$ref": "#/parameters/accountIdParam"
      },
      {
        "$ref": "#/parameters/callIdParam"
      }
    ],
    "responses": {
      "200": {
        "description": "OK",
        "schema": {
          "$ref": "#/definitions/CallLogFull"
        }
      },
                "401": {
                    "$ref": "#/responses/response401"
                },
                "403": {
                    "$ref": "#/responses/response403"
                },
                "404": {
                    "$ref": "#/responses/response404"
                }
    },
    "security": [
      {
        "apiKey": []
      }
    ]
  }
}
</pre>

<hr>

In `/accounts/{account_id}/media`  

*Added __Create media__*
<pre>
"post": {
  "security": [
      {
          "apiKey": []
      }
  ],
  "tags": [
      "media"
  ],
  "summary": "Add a media object to your account that can be used as a greeting or hold music. Users may create a media by using the built-in Text-to-speech (TTS) facility or upload a file of their choice. (Note: The maximum size for media files or JSON objects included with a POST or PUT request is 10 MB)",
  "description": "See Account Media for more info on the properties.",
  "operationId": "create-account-media",
  "consumes": [
      "application/json"
  ],
  "produces": [
      "application/json"
  ],
  "parameters": [
      {
          "$ref": "#/parameters/accountIdParam"
      },
      {
          "name": "data",
          "in": "body",
          "description": "Media data",
          "required": false,
          "schema": {
              "$ref": "#/definitions/CreateMediaParams"
          }
      }
  ],
  "responses": {
      "201": {
          "description": "Created",
          "schema": {
              "$ref": "#/definitions/MediaFull"
          }
      },
      "401": {
          "$ref": "#/responses/response401"
      },
      "403": {
          "$ref": "#/responses/response403"
      },
      "422": {
          "$ref": "#/responses/response422"
      }
  }
}
</pre>

## In parameters

*Added:*
<pre>