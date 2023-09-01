You can use PriceSearch for getting hotel prices. If you just want to get the best price send **"getOnlyBestOffers": true** and use the getoffers method

[http://docs.santsg.com/tourvisio/hproduct/#pricesearch](http://docs.santsg.com/tourvisio/hproduct/#pricesearch)

```js
var searchByRegionRequest = new PriceSearchRequest
        {
            Culture = "tr-TR",
            ProductType = ProductTypes.Hotel,
            Currency = "EUR",
            Nationality = "TR",
            Night = 14,
            Products = new List<string>
            {
                "101034"//Rixos Sungate Hotel Kemer  
            },
            RoomCriteria = new List<RoomCriteria>
            {
                new RoomCriteria
                {
                    Adult = 2, 
                    //ChildAges = new List<int>() //No Child
                    ChildAges = new List<int>{ 2, 7 }// 2 Childs
                }
            },
            CheckAllotment = true,
            CheckIn = "2023-08-10",
            CheckStopSale = true,
            MarkupPrice = new SearchMarkupPrice
            {
                Currency = "EUR",
                Percent = 20
            },
            GetOnlyBestOffers = true,
            GetOnlyDiscountedPrice = false
        };  
        _actionFields.Token = _loginResponse.Token;
        var searchRegionResponse = await HotelAction.Search(searchByRegionRequest, _actionFields);   
```