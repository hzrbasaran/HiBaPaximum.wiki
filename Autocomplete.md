```js
var autocompleteRequest = new AutocompleteRequest
{
   Culture = "tr-TR",
   Query = "anta",
   ProductType = ProductTypes.Hotel
};
_actionFields.Token = _loginResponse.Token;
var autocompleteResponse = await AutocompleteAction.Get(autocompleteRequest, _actionFields);
```

### Sample Autocomplete JSON response
```json
{
  "body": {
    "items": [
      {
        "type": 1,
        "geolocation": {
          "longitude": "30.70838",
          "latitude": "36.87536"
        },
        "country": {
          "id": "TR",
          "name": "Türkiye"
        },
        "state": {
          "id": "10828",
          "name": "Türk Rivierası"
        },
        "city": {
          "id": "23494",
          "name": "Antalya"
        },
        "provider": 2,
        "hotelCount": 289
      },
      {
        "type": 1,
        "geolocation": {
          "longitude": "30.70838",
          "latitude": "36.87536"
        },
        "country": {
          "id": "TR",
          "name": "Türkiye"
        },
        "city": {
          "id": "10828",
          "name": "Türk Rivierası"
        },
        "provider": 2,
        "hotelCount": 0
      }
    ]
  }
}
```