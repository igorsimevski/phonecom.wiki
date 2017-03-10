Welcome to the phonecom wiki!
## JSON Configuration
In order the Phone.com API to be invoked, a JSON configuration file should be provided. The configuration file is used to provide the OAuth2 Authentication information. It is defined with the following format:  
```json
{
  "config": [
    {
      "type" : "main",
      "apiKeyPrefix" : "Bearer",
      "apiKey" : "Place your API key here",
      "accountId" : 1315091
    }
  ]
}