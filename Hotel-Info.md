```js
var hotelInfoRequest = new ProductInfoRequest()
{
   Culture = "tr-TR",
   ProductType = ProductTypes.Hotel,
   Product = "101034",//Rixos Sungate Hotel Kemer
   OwnerProvider = 2
};
_actionFields.Token = _loginResponse.Token;
var hotelInfoResponse = await HotelAction.ProductInfo(hotelInfoRequest, _actionFields);        
```

## Sample JSON Response
```json
{
  "hotel": {
    "seasons": [
      {
        "name": "General",
        "textCategories": [
          {
            "name": "Location",
            "presentations": [
              {
                "textType": 3,
                "text": "This club resort has its own private 1000-metre-long beach, a marina and two private ports. The conference hotel is located in the resort of Kemer, just 1 km from the centre of Beldibi and the beach, 25 km from the city of Antalya, and approximately 50 km from Antalya Airport."
              }
            ]
          },
          {
            "name": "Facilities",
            "presentations": [
              {
                "textType": 3,
                "text": "With its multitude of different areas and luxurious architecture constructed in a way as to protect the many surrounding pine trees, the hotel enables its guests to constantly explore a new living space during their stay here. Embracing the natural splendour of the fresh Mediterranean air, the complex occupies 250,000 m² of land. Facilities available to guests at the air-conditioned, 931-room establishment include a lobby with 24-hour reception and check-out services, a hotel safe, currency exchange facilities, a cloakroom, lift access and a newspaper stand. Guests can relax in the games room, cafe or bar, enjoy a night out in the disco and dine in the restaurant, while younger guests are sure to enjoy the kids' club and children's playground. Further facilities include a hairdressing salon, conference facilities, WLAN Internet access, room and laundry services (fees apply to both), a car park and a bicycle hire service (fees apply)."
              }
            ]
          },
          {
            "name": "Rooms",
            "presentations": [
              {
                "textType": 3,
                "text": "All rooms feature an en suite bathroom with a shower, bathtub, make-up mirror and hairdryer, as well as a double or king-size bed, minibar/fridge, satellite TV, Internet access and a direct dial telephone in the room and bathroom. Carpeted floors, centrally regulated air conditioning and heating, an in-room safe and a radio are other standard features of all guest rooms."
              }
            ]
          },
          {
            "name": "Sports/Entertainment",
            "presentations": [
              {
                "textType": 3,
                "text": "Guests can enjoy an active day by attending various daily activities such as good-morning exercises, archery, volleyball, beach volleyball, boccia, darts, water polo, Pilates, aqua fit, aerobics, dance courses, stepping and football. The hotel has both indoor and heated outdoor swimming pools with a children's swimming area and a poolside snack bar where sun loungers and parasols are laid out ready for use. Guests may also relax in the steam room (fees apply) or sauna, work out in the gym, or, for an additional fee, choose from a selection of spa and massage treatments. A number of water sports are offered for a fee on the nearby sandy beach. These include waterskiing, jet skiing, diving, surfing, windsurfing, motor boating, banana boating, sailing, catamaran boating and canoeing. Other sport and leisure activities include tennis (fees apply), table tennis, pool/snooker (fees apply), basketball and bowling (fees apply). The hotel also organises entertainment programmes for adults and children. Sun loungers and parasols can also be hired for a fee on the beach."
              }
            ]
          },
          {
            "name": "Meals",
            "presentations": [
              {
                "textType": 3,
                "text": "The hotel offers all-inclusive packages."
              }
            ]
          },
          {
            "name": "Payment",
            "presentations": [
              {
                "textType": 3,
                "text": "American Express, MasterCard and VISA are accepted as methods of payment."
              }
            ]
          }
        ],
        "facilityCategories": [
          {
            "name": "General",
            "facilities": [
              {
                "id": "67",
                "name": "Klima",
                "isPriced": false
              },
              {
                "id": "68",
                "name": "Lobi",
                "isPriced": false
              },
              {
                "id": "69",
                "name": "24 Saat Oda Servisi",
                "isPriced": false
              },
              {
                "id": "70",
                "name": "24 Saat Oda Girişi",
                "isPriced": false
              },
              {
                "id": "71",
                "name": "Kasa",
                "isPriced": false
              },
              {
                "id": "72",
                "name": "Döviz Bürosu",
                "isPriced": false
              },
              {
                "id": "73",
                "name": "Vestiyer",
                "isPriced": false
              },
              {
                "id": "75",
                "name": "Asansör",
                "isPriced": false
              },
              {
                "id": "76",
                "name": "Kafeterya",
                "isPriced": false
              },
              {
                "id": "77",
                "name": "Gazete Büfesi",
                "isPriced": false
              },
              {
                "id": "78",
                "name": "Minimarket",
                "isPriced": false
              },
              {
                "id": "79",
                "name": "Dükkanlar",
                "isPriced": false
              },
              {
                "id": "80",
                "name": "Kuaför",
                "isPriced": false
              },
              {
                "id": "81",
                "name": "Bar(lar)",
                "isPriced": false
              },
              {
                "id": "83",
                "name": "Gece Klubü",
                "isPriced": false
              },
              {
                "id": "87",
                "name": "Oyun Salonu",
                "isPriced": false
              },
              {
                "id": "89",
                "name": "Restoran(lar) (Klimalı)",
                "isPriced": false
              },
              {
                "id": "90",
                "name": "Restoran(lar) (Sigara İçilmeyen)",
                "isPriced": false
              },
              {
                "id": "91",
                "name": "Restoran(lar) (Çocuk İskemleli)",
                "isPriced": false
              },
              {
                "id": "92",
                "name": "Konferans Odası",
                "isPriced": false
              },
              {
                "id": "94",
                "name": "İnternet",
                "isPriced": false
              },
              {
                "id": "95",
                "name": "Kablosuz İnternet",
                "isPriced": false
              },
              {
                "id": "96",
                "name": "Oda Servisi",
                "isPriced": true
              },
              {
                "id": "97",
                "name": "Kuru Temizleme Servisi",
                "isPriced": true
              },
              {
                "id": "98",
                "name": "Sağlık Odası",
                "isPriced": true
              },
              {
                "id": "100",
                "name": "Bisiklet Kiralama",
                "isPriced": true
              },
              {
                "id": "101",
                "name": "Açık Otopark",
                "isPriced": false
              },
              {
                "id": "103",
                "name": "Çocuk Klubü",
                "isPriced": false
              },
              {
                "id": "104",
                "name": "Oyun Odası",
                "isPriced": false
              },
              {
                "id": "194",
                "name": "TV Odası",
                "isPriced": false
              }
            ]
          }
        ]
      }
    ],
    "address": {
      "city": {
        "name": "Beldibi",
        "provider": 0,
        "isTopRegion": false
      },
      "addressLines": [
        "Çifteçeşmeler Mevkii",
        "Beldibi 1",
        "Kemer",
        "Antalya"
      ],
      "geolocation": {
        "longitude": "30.57045",
        "latitude": "36.70122"
      }
    },
    "faxNumber": "+902428249755",
    "phoneNumber": "+902428240000",
    "homePage": "http://www.rixos.com/rixos-sungate",
    "stopSaleGuaranteed": 0,
    "stopSaleStandart": 0,
    "handicaps": [],
    "geolocation": {
      "longitude": "30.57045",
      "latitude": "36.70122"
    },
    "stars": 5,
    "rating": 5.38783,
    "themes": [
      {
        "id": "39",
        "name": "Tatil Köyü"
      },
      {
        "id": "42",
        "name": "Termal-SPA-Otel"
      },
      {
        "id": "48",
        "name": "Toplantı Oteli"
      }
    ],
    "location": {
      "name": "Beldibi",
      "latitude": "36.7174",
      "longitude": "30.5648",
      "provider": 2,
      "isTopRegion": false,
      "id": "23498"
    },
    "country": {
      "name": "Türkiye",
      "provider": 0,
      "isTopRegion": false,
      "id": "TR"
    },
    "city": {
      "name": "Beldibi",
      "latitude": "36.7174",
      "longitude": "30.5648",
      "provider": 2,
      "isTopRegion": false,
      "id": "23498"
    },
    "giataInfo": {
      "hotelId": "56396",
      "destinationId": "5677"
    },
    "hotelCategory": {
      "name": "5",
      "id": "5",
      "code": "5"
    },
    "provider": 2,
    "description": {
      "text": "This club resort has its own private 1000-metre-long beach, a marina and two private ports. The conference hotel is located in the resort of Kemer, just 1 km from the centre of Beldibi and the beach, 25 km from the city of Antalya, and approximately 50 km from Antalya Airport.With its multitude of different areas and luxurious architecture constructed in a way as to protect the many surrounding pine trees, the hotel enables its guests to constantly explore a new living space during their stay here. Embracing the natural splendour of the fresh Mediterranean air, the complex occupies 250,000 m² of land. Facilities available to guests at the air-conditioned, 931-room establishment include a lobby with 24-hour reception and check-out services, a hotel safe, currency exchange facilities, a cloakroom, lift access and a newspaper stand. Guests can relax in the games room, cafe or bar, enjoy a night out in the disco and dine in the restaurant, while younger guests are sure to enjoy the kids' club and children's playground. Further facilities include a hairdressing salon, conference facilities, WLAN Internet access, room and laundry services (fees apply to both), a car park and a bicycle hire service (fees apply).All rooms feature an en suite bathroom with a shower, bathtub, make-up mirror and hairdryer, as well as a double or king-size bed, minibar/fridge, satellite TV, Internet access and a direct dial telephone in the room and bathroom. Carpeted floors, centrally regulated air conditioning and heating, an in-room safe and a radio are other standard features of all guest rooms.Guests can enjoy an active day by attending various daily activities such as good-morning exercises, archery, volleyball, beach volleyball, boccia, darts, water polo, Pilates, aqua fit, aerobics, dance courses, stepping and football. The hotel has both indoor and heated outdoor swimming pools with a children's swimming area and a poolside snack bar where sun loungers and parasols are laid out ready for use. Guests may also relax in the steam room (fees apply) or sauna, work out in the gym, or, for an additional fee, choose from a selection of spa and massage treatments. A number of water sports are offered for a fee on the nearby sandy beach. These include waterskiing, jet skiing, diving, surfing, windsurfing, motor boating, banana boating, sailing, catamaran boating and canoeing. Other sport and leisure activities include tennis (fees apply), table tennis, pool/snooker (fees apply), basketball and bowling (fees apply). The hotel also organises entertainment programmes for adults and children. Sun loungers and parasols can also be hired for a fee on the beach.The hotel offers all-inclusive packages.American Express, MasterCard and VISA are accepted as methods of payment."
    },
    "id": "101034",
    "name": "Rixos Sungate"
  }
}
```