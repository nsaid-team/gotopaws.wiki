##Petfinder

Full petfinder api documentation is available at (https://www.petfinder.com/developers/api-docs). Petfinder allows a variety of GET calls against their api, requiring only simple key authentication (POST, PUT, and DELETE are not implemented at this time). A developer key can be requested from (https://www.petfinder.com/developers/api-key). Obtaining a key will entitle you to:

  - Total requests per day: 10,000
  - Records per request: 1,000
  - Maximum records per search: 2,000

Responses are available in XML (by default) and JSON, which we used (specified using the fomrat=json argument and value). Several calls are available, but these are the ones we used:

  - shelter.find
  - shelter.getPets
  - pet.get

Example call:

  `http://api.petfinder.com/shelter.get?key=2933122e170793b4d4b60358e67ecb65&id=TX1148&format=json`

Example output:

    `{

    "@encoding": "iso-8859-1",
    "@version": "1.0",
    "petfinder": {
        "@xmlns:xsi": "http://www.w3.org/2001/XMLSchema-instance",
        "shelter": {
            "country": {
                "$t": "US"
            },
            "longitude": {
                "$t": "-97.7428"
            },
            "name": {
                "$t": "Small Chance Rescue"
            },
            "phone": {
                "$t": "512-699-7244    "
            },
            "state": {
                "$t": "TX"
            },
            "address2": {},
            "email": {
                "$t": "info@smallchancerescue.com"
            },
            "city": {
                "$t": "Austin"
            },
            "zip": {
                "$t": "78766"
            },
            "fax": {},
            "latitude": {
                "$t": "30.2669"
            },
            "id": {
                "$t": "TX1148"
            },
            "address1": {
                "$t": "P.O. Box 10033"
            }
        },
        "header": {
            "timestamp": {
                "$t": "2015-07-21T21:49:55Z"
            },
            "status": {
                "message": {},
                "code": {
                    "$t": "100"
                }
            },
            "version": {
                "$t": "0.1"
            }
        },
        "@xsi:noNamespaceSchemaLocation": "http://api.petfinder.com/schemas/0.9/petfinder.xsd"
    }
    }`



##Yelp

https://www.yelp.com/developers/documentation/v2/overview

Consumer Key    KUvBeJ9O5nV23Bg5lBGLUA
Consumer Secret     K-xQZ9Y8moKw1C71Qsn61MaM0t0
Token   VchJDQRV1LyH_ZHoawrotybgyuuVN-IW
Token Secret    eWqGCYQrFV9QcE2Ok6LuTvx6p7g

API v1.0 (deprecated)
YWSID
Key     Y8oEk4_tEQD_vJIEgXj3Gg

I wasn't able to grab these with just a rest call in a browser on account of oauth, so I created a short python script, dataset_creator.py, to rely on python modules to do it for me.

**GotoPaws**

API Documentation: http://docs.gotopaws1.apiary.io/#

API Blueprint Editor: https://app.apiary.io/gotopaws1/editor 