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

    **"contracts"**: [{"id": 1}, {"id": 2}, {"id": 3}] - needs special treatment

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

      "/contracts/{contractId}/paket/{paketId}" - assign paket to contract which automatically assigns contract to paket
    
    delete:
      "/pakets" - delete paket/pakets
      "/pakets/{paketId}" - delete paket by id

      "/contracts/{contractId}/paket/{paketId}" - delete paket from contract? which automatically deletes contract from paket


Every put, post and get will return you paket or pakets.

## Create paket

To create paket you can post every or some fields except *id* and contracts on 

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

To add contracts, you should send another query

    put "contracts/{contractId}/paket/{paketId}" 

## Read pakets
You can get whole information about one paket if you hit
    "/pakets/{paketId}"

This will return you the same result but in different shapes

    get:
      "/pakets"
      "/pakets/short"
      "/pakets/ids" 


Result of

    get "/pakets/ids" 

will look like this

    {
      "data": [
        {
            "id": 1
        },
        {
            "id": 2
        },
        {
            "id": 3
        }
      ],
      "meta": {
        "totalElements": 3,
        "currentPage": 1,
        "pagesTotal": 1,
        "elementsPerPage": 6,
        "currentElements": 3
      }
    }

### How to search and sort

Now search available by following fields
*they can be updated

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

Following query 

    get  "/pakets?title=Morning&active=true&term=2&sort=title,asc&page=1&size=9"

will return you page of size 9 with all active pakets that contain morning in title, have term 2, and sorted by title in ascending way.

Or

    get  "/pakets?search=2"

will find every paket that contain 2 in any field.

Also you can mix it.

## How to update paket

For everything except contracts and id you can 

    put "/pakets"

Only mandatory field is id of pakets needs to be updated:

    [
      {
       "id": 7,
       "title": "Updated title",
       "cost": 30
      },
      {
       "id": 8,
       "guestVisits": 5,
       "active": false
      }
    ]

To update contract you need to send another query

    put "/contracts/{contractId}/paket/{paketId}"

or

    delete "/contracts/{contractId}/paket/{paketId}"

## How to delete paket

You can delete bunch of pakets or one paket
  
    delete "/pakets" 

    [
      {
        "id": 7
      },
      {
        "id": 8
      }
    ]

or 

    delete "/pakets/{paketId}"