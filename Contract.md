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
