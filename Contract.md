Fields you can do something with:

            "id": 4,            
            "startDate": "05-07-2018",
            "endDate": "05-07-2019",
            "credit": 10000,
            "packageId": 2, - needs special treatment
            "clientId": 3, - needs special treatment
            "active": true,
            "cards": [] - needs special treatment

What you will find in this chapter :

      post:
        "/contracts" - create all contracts fields accept "cards", "pakageId", "clientId"

      get:
        "/contracts" - read everything, also you can search by any fiels and sort
        "/contracts/short" - short version of above
        "/contracts/ids" - returns only ids of above

        "/contracts/{contractId}" - get contracts by id

      put:
        "/contracts" - update all fields of contract/contracts except "cards", "pakageId", "clientId"

        "/contracts/{contractId}/paket/{paketId}" - assign paket to contract which automatically assigns contract to paket
        "/contracts/{contractId}/client/{clientId}" - assign client to contract which automatically assigns contract to client
        "/contracts/{contractId}/card/{cardId}" - assign card to contract which automatically assigns card to client
        "/contracts/{contractId}/cards" - assign cards to contract which automatically assigns card to client

      delete:
        "/contracts" - delete contract/contracts
        "/contracts/{contractId}" - delete contract by id

        "/contracts/{contractId}/paket/{paketId}" - delete paket from contract, which automatically deletes contract from paket

        "/contracts/{contractId}/client/{clientId}" - delete client from contract, which automatically deletes contract from client
        "/contracts/{contractId}/card/{cardId}" - delete card from contract, which automatically deletes contract from card
        "/contracts/{contractId}/cards" - delete cards from contract, which automatically contract from contracts


## Create

> method: `POST`  
uri: `/contracts`  
accept: List  

      [
          {
              "startDate": "03-08-2018",
              "endDate": "03-08-2019",
              "credit": 10000,
              "active": true
          }
      ]

Success Response:

* Code: 200
* Content:

      {
          "data": [
              {
                  "id": 1004,
                  "createdBy": "Admin",
                  "creationDate": "02-01-2019 21-21-12",
                  "lastModifiedBy": "Admin",
                  "lastModifiedDate": "02-01-2019 21-21-12",
                  "startDate": "03-08-2018",
                  "endDate": "03-08-2019",
                  "credit": 10000,
                  "packageId": null,
                  "clientId": null,
                  "active": true,
                  "cards": null
              }
          ],
          "meta": {
              "totalElements": 1,
              "currentPage": 1,
              "pagesTotal": 1,
              "elementsPerPage": 1,
              "currentElements": 1
          }
      }

To assign paket, client and card you need to make separate requests:

For paket:

> method: `PUT`  
uri: `/contracts/{contractId}/paket/{paketId}`  
accept: nothing  

For client:

> method: `PUT`  
uri: `/contracts/{contractId}/client/{clientId}`  
accept: nothing  

For card

> method: `PUT`  
uri: `/contracts/{contractId}/card/{cardId}`  
accept: nothing  

OR

> method: `PUT`  
uri: `/contracts/{contractId}/cards`  
accept: List  

      [
        {"id": 4}, 
        {"id": 5}
      ]

Now your contract is full

## Read

> method: `GET`  
uri: `/contracts`  
accept: nothing  

OR

> method: `GET`  
uri: `/contracts/short`  
accept: nothing  

OR

> method: `GET`  
uri: `/contracts/ids`  
accept: nothing  

Success Response:

* Code: 200
* Content:

      {
          "data": [
              {
                  "id": 3,
                  "cards": [
                      {
                          "id": 3
                      }
                  ]
              },
              {
                  "id": 4,
                  "cards": [
                      {
                          "id": 4
                      }
                  ]
              },
              {
                  "id": 5,
                  "cards": [
                      {
                          "id": 5
                      }
                  ]
              },
              {
                  "id": 6,
                  "cards": [
                      {
                          "id": 6
                      }
                  ]
              },
              {
                  "id": 7,
                  "cards": [
                      {
                          "id": 7
                      }
                  ]
              },
              {
                  "id": 8,
                  "cards": [
                      {
                          "id": 8
                      }
                  ]
              }
          ],
          "meta": {
              "totalElements": 12,
              "currentPage": 1,
              "pagesTotal": 2,
              "elementsPerPage": 6,
              "currentElements": 6
          }
      }

OR

> method: `GET`  
uri: `/contracts/{contractId}`  
accept: nothing  

## Update

> method: `PUT`  
uri: `/contracts`  
accept: List  

      [
          {
              "id": 1
              "startDate": "03-08-2018",
              "endDate": "03-08-2019",
              "credit": 10000,
              "active": true
          }
      ]

For other entities you should make another query:

For paket:

> method: `PUT`  
uri: `/contracts/{contractId}/paket/{paketId}`  
accept: nothing  

AND

> method: `DELETE`   
uri: `/contracts/{contractId}/paket/{paketId}`  
accept: nothing  

For client:

> method: `PUT`  
uri: `/contracts/{contractId}/client/{clientId}`  
accept: nothing  

AND

> method: `DELETE`  
uri: `/contracts/{contractId}/client/{clientId}`  
accept: nothing  

For card

> method: `PUT`  
uri: `/contracts/{contractId}/card/{cardId}`  
accept: nothing  

OR

> method: `PUT`  
uri: `/contracts/{contractId}/cards`  
accept: List  

      [
        {"id": 4}, 
        {"id": 5}
      ]

AND

> method: `DELETE`  
uri: `/contracts/{contractId}/card/{cardId}`  
accept: nothing  

OR

> method: `DELETE`  
uri: `/contracts/{contractId}/cards`  
accept: List  

      [
        {"id": 4}, 
        {"id": 5}
      ]

## Delete

> method: `DELETE`  
uri: `/contracts`  
accept: List  

      [
        {"id": 4}, 
        {"id": 5}
      ]

OR

> method: `DELETE`  
uri: `/contracts/{contractId}`  
accept: nothing  