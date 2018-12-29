Fields you can do something with:

    "id": 1,
    "title": "Classic",
    "term": 2,
    "price": 15000,
    "freezeTimes": 2,
    "freezeDays": 20,
    "freezeMinTerm": 20,
    "accessWithoutCardTimesLimit": 2,
    "autoActivateAfterDays": 10,
    "guestVisits": 1,
    "openDateAllowed": true,
    "usersMin": 1,
    "limitVisitTime": true,
    "visitTime": 100,
    "limitAdditionalServices": false,
    "limitUsageByPaymentPercentage": true,
    "active": true,
    "purchasable": true

    "contracts": [{"id": 1}, {"id": 2}, {"id": 3}] - needs special treatment

What you will find in this chapter :

    post:
      "/pakets" - create all paket/pakets fields accept "contracts"
    get:
      "/pakets" - read everything, also you can search by any fiels and sort
      "/pakets/short" - short version of above
      "/pakets/ids" - returns only ids of above

      "/pakets/{paketId}" - get packet by id
  
    put:
      "/pakets" - update all fields of paket/pakets accept contracts

      "contracts/{contractId}/paket/{paketId}" - assign paket to contract which automatically assigns contract to paket
    delete:
      "/pakets" - delete paket/pakets
      "/pakets/{paketId}" - delete paket by id

      "contracts/{contractId}/paket/{paketId}" - delete paket from contract? which automatically deletes contract from paket


### Create paket

To create paket you can post every or some fields except id and contracts on 

    post "/pakets"

one or more pakets.

It can look like this:

    [
      {
        "title": "Classic Morning",
        "term": 2,
        "price": 15000,
        "freezeTimes": 2,
        "active": true,
        "purchasable": true
      },
      {
        "title": "Classic Morning",
        "term": 2,
        "price": 15000,
        "active": true,
        "purchasable": true,
        "guestVisits": 1,
        "openDateAllowed": true
      }
    ]

If you need to add contracts, you should 

    put "contracts/{contractId}/paket/{paketId}" 