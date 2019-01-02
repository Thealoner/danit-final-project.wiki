Fields you can do something with:

            "id": 2,
            "firstName": "Camille",
            "lastName": "Gilfoy",
            "gender": "Female",
            "birthDate": "06-05-1988",
            "phoneNumber": "285-186-2191",
            "email": "cgilfoy1@storify.com",
            "active": true,
            "contracts": [{},{},{}] - needs special treatment

Let's consider how you can perform CRUD operations on client

## Create

> method: `POST`  
uri: `/clients`  
accept: List

      [
        {
            "firstName": "Name",
            "lastName": "Surname",
            "gender": "Female",
            "birthDate": "17-03-1979",
            "phoneNumber": "958-143-9304",
            "email": "name3132@amazonaws.com",
            "active": true
        }
      ]

Success Response:

* Code: 200 
* Content:

       {
          "data": [
              {
                "id": 1002,
                "createdBy": "Admin",
                "creationDate": "02-01-2019 17-40-59",
                "lastModifiedBy": "Admin",
                "lastModifiedDate": "02-01-2019 17-40-59",
                "firstName": "Name",
                "lastName": "Surname",
                "gender": "Female",
                "birthDate": "17-03-1979",
                "phoneNumber": "958-143-9304",
                "email": "name3132@amazonaws.com",
                "active": true,
                "contracts": null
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

The only field left to create is "contracts". This can be done after client is already created by query above.

Notice, that client can have a lot of contracts, but contract can have only one client, so if you try to assign contract that have been used by another client you will fail.

How to add contract
1) If you already created a contract
So, let say we recently created an empty contract and it have id = 1001. (you will find a tutorial of how to make it in another chapter) 

To assign a contract to client you should

> method: `PUT`  
uri: `/clients/{clientId}/contract/{contractId}`  
accept: nothing

Success Response:
    
* Code: 200 Success 
* Content:        
        (here is a data of assigned contract)


Error Response:

* Code: 403 Forbidden
* Content: 

        {
          "timestamp": "02-01-2019",
          "status": 403,
          "error": "Forbidden",
          "message": "Access Denied",
          "path": "/clients"
        }
2) If you haven`t yet created a contract
Then this will create an empty contract and assign it to the client (if you want to do something with this contract see Contract):

> method: `POST`  
uri: `/clients/{clientId}/contracts`  
accept: List

      [
        {
            "startDate": "03-08-2018",
            "endDate": "03-08-2019"
        }
      ]

Success Response:

* Code: 200 
* Content:

       {
         "data": {
            "id": 1002,
                "createdBy": "Admin",
                "creationDate": "02-01-2019 17-40-59",
                "lastModifiedBy": "Admin",
                "lastModifiedDate": "02-01-2019 17-40-59",
                "firstName": "Name",
                "lastName": "Surname",
                "gender": "Female",
                "birthDate": "17-03-1979",
                "phoneNumber": "958-143-9304",
                "email": "name3132@amazonaws.com",
                "active": true,
        "contracts": [
            {
                "id": 1002,
                "createdBy": "Admin",
                "creationDate": "02-01-2019 19-31-09",
                "lastModifiedBy": "Admin",
                "lastModifiedDate": "02-01-2019 19-31-10",
                "startDate": "03-08-2018",
                "endDate": "03-08-2019",
                "credit": null,
                "packageId": null,
                "clientId": 1002,
                "active": null,
                "cards": null
              }
           ]
           },
           "meta": {
              "totalElements": 1,
              "currentPage": 1,
              "pagesTotal": 1,
              "elementsPerPage": 1,
              "currentElements": 1
            }
      }


## Read

> method: `GET`  
uri: `/clients`  
accept: nothing

Success Response:
    
* Code: 200 Success 
* Content: 

      {
       "data": [
          {
            "id": 1,
            "createdBy": "SuperUser",
            "creationDate": "02-01-2019 14-52-10",
            "lastModifiedBy": "Admin",
            "lastModifiedDate": "02-01-2019 14-55-00",
            "firstName": "Nmae",
            "lastName": "Lawtie",
            "gender": "Female",
            "birthDate": "17-03-1979",
            "phoneNumber": "958-143-9304",
            "email": "plawtie0@amazonaws.com",
            "active": true,
            "contracts": [
                {
                    "id": 1,
                    "createdBy": "SuperUser",
                    "creationDate": "02-01-2019 14-52-10",
                    "lastModifiedBy": "SuperUser",
                    "lastModifiedDate": "02-01-2019 14-52-10",
                    "startDate": "01-10-2018",
                    "endDate": "01-10-2019",
                    "credit": 10000,
                    "packageId": 2,
                    "clientId": 1,
                    "active": true,
                    "cards": [
                        {
                            "id": 1,
                            "createdBy": "SuperUser",
                            "creationDate": "02-01-2019 14-52-10",
                            "lastModifiedBy": "SuperUser",
                            "lastModifiedDate": "02-01-2019 14-52-10",
                            "code": "999666555123",
                            "active": true,
                            "contractId": 1
                        }
                    ]
                },
                {
                    "id": 2,
                    "createdBy": "SuperUser",
                    "creationDate": "02-01-2019 14-52-10",
                    "lastModifiedBy": "SuperUser",
                    "lastModifiedDate": "02-01-2019 14-52-10",
                    "startDate": "30-11-2018",
                    "endDate": "30-11-2019",
                    "credit": 10000,
                    "packageId": 3,
                    "clientId": 1,
                    "active": true,
                    "cards": [
                        {
                            "id": 2,
                            "createdBy": "SuperUser",
                            "creationDate": "02-01-2019 14-52-10",
                            "lastModifiedBy": "SuperUser",
                            "lastModifiedDate": "02-01-2019 14-52-10",
                            "code": "999777856412",
                            "active": true,
                            "contractId": 2
                              }
                          ]
                      }
                  ]
              }, ......
           ],
           "meta": {
              "totalElements": 32,
              "currentPage": 1,
              "pagesTotal": 6,
              "elementsPerPage": 6,
              "currentElements": 6
             }
            }
       

> method: `GET`  
uri: `/clients/short`  
accept: nothing

Success Response:
    
* Code: 200 Success 
* Content: 

      {
       "data": [
        {
            "id": 1,
            "firstName": "Nmae",
            "lastName": "Lawtie",
            "gender": "Female",
            "birthDate": "17-03-1979",
            "phoneNumber": "958-143-9304",
            "email": "plawtie0@amazonaws.com",
            "active": true
        },
        {
            "id": 2,
            "firstName": "Camille",
            "lastName": "Gilfoy",
            "gender": "Female",
            "birthDate": "06-05-1988",
            "phoneNumber": "285-186-2191",
            "email": "cgilfoy1@storify.com",
            "active": true
        },
        {
            "id": 3,
            "firstName": "Camille",
            "lastName": "Drohane",
            "gender": "Female",
            "birthDate": "30-08-2005",
            "phoneNumber": "708-735-5298",
            "email": "mdrohane2@arizona.edu",
            "active": true
        },
        {
            "id": 4,
            "firstName": "Trace",
            "lastName": "Mattia",
            "gender": "Male",
            "birthDate": "22-03-1993",
            "phoneNumber": "124-104-7181",
            "email": "tmattia3@theatlantic.com",
            "active": true
        },
        {
            "id": 5,
            "firstName": "Ly",
            "lastName": "Lotherington",
            "gender": "Male",
            "birthDate": "17-11-1996",
            "phoneNumber": "124-104-7181",
            "email": "llotherington4@wikipedia.org",
            "active": true
        },
        {
            "id": 6,
            "firstName": "Thomasa",
            "lastName": "Feechum",
            "gender": "Female",
            "birthDate": "16-07-1973",
            "phoneNumber": "261-676-6376",
            "email": "tfeechum5@posterous.com",
            "active": true
        }
          ],
          "meta": {
              "totalElements": 32,
              "currentPage": 1,
              "pagesTotal": 6,
              "elementsPerPage": 6,
              "currentElements": 6
             }
            }

> method: `GET`  
uri: `/clients/ids`  
accept: nothing

Success Response:
    
* Code: 200 Success 
* Content: 

    (I will drop this for the sake of saving space)


> method: `GET`  
uri: `/clients/{clientId}`  
accept: nothing

Success Response:
    
* Code: 200 Success 
* Content: 

      {
       "data": {
          "id": 6,
          "createdBy": "SuperUser",
          "creationDate": "02-01-2019 14-52-10",
          "lastModifiedBy": "SuperUser",
          "lastModifiedDate": "02-01-2019 14-52-10",
          "firstName": "Thomasa",
          "lastName": "Feechum",
          "gender": "Female",
          "birthDate": "16-07-1973",
          "phoneNumber": "261-676-6376",
          "email": "tfeechum5@posterous.com",
          "active": true,
          "contracts": [
            {
                "id": 7,
                "createdBy": "SuperUser",
                "creationDate": "02-01-2019 14-52-10",
                "lastModifiedBy": "SuperUser",
                "lastModifiedDate": "02-01-2019 14-52-10",
                "startDate": "19-05-2018",
                "endDate": "19-05-2019",
                "credit": 10000,
                "packageId": 2,
                "clientId": 6,
                "active": true,
                "cards": [
                    {
                        "id": 7,
                        "createdBy": "SuperUser",
                        "creationDate": "02-01-2019 14-52-10",
                        "lastModifiedBy": "SuperUser",
                        "lastModifiedDate": "02-01-2019 14-52-10",
                        "code": "999447856951",
                        "active": true,
                        "contractId": 7
                    }
                ]
            }
        ]
      },
      "meta": {
        "totalElements": 1,
        "currentPage": 1,
        "pagesTotal": 1,
        "elementsPerPage": 1,
        "currentElements": 1
       }
      }

Error Response:

* Code: 404 Not Found
* Content: 

        {
          "timestamp": "02-01-2019 18-15-54",
          "message": "Cant find client with id=78",
          "details": "uri=/clients/78"
        }

OR

* Code: 403 Forbidden
* Content: 

        {
          "timestamp": "02-01-2019",
          "status": 403,
          "error": "Forbidden",
          "message": "Access Denied",
          "path": "/clients"
        }


Also, you can read all contracts of the client by

> method: `GET`  
uri: `/clients/{clientId}/contracts/ids`  
accept: nothing

OR

> method: `GET`  
uri: `/clients/{clientId}/contracts/short`  
accept: nothing

OR

> method: `GET`  
uri: `/clients/{clientId}/contracts`  
accept: nothing

Success Response:
    
* Code: 200 Success 
* Content: 

      {
          "data": [
               {
                  "id": 3,
                  "createdBy": "SuperUser",
                  "creationDate": "02-01-2019 14-52-10",
                  "lastModifiedBy": "SuperUser",
                  "lastModifiedDate": "02-01-2019 14-52-10",
                  "startDate": "03-08-2018",
                  "endDate": "03-08-2019",
                  "credit": 10000,
                  "packageId": 2,
                  "clientId": 2,
                  "active": true,
                  "cards": [
                       {
                          "id": 3,
                          "createdBy": "SuperUser",
                          "creationDate": "02-01-2019 14-52-10",
                          "lastModifiedBy": "SuperUser",
                          "lastModifiedDate": "02-01-2019 14-52-10",
                          "code": "999888775784",
                          "active": true,
                          "contractId": 3
                      }
                  ]
               }
           ],
            "meta": {
               "totalElements": 1,
               "currentPage": 1,
               "pagesTotal": 1,
               "elementsPerPage": 6,
               "currentElements": 1
          }
      }

## Update

You can update every field partially or at once except contract by

> method: `PUT`  
uri: `/clients`  
accept: List

      [
        {
            "id": 1002,
            "firstName": "Updated Name",
            "gender": "Female",
            "birthDate": "17-03-1990",
            "email": "updatedemail@mail.com",
            "active": false
        }
      ]

Success Response:

* Code: 200 
* Content:

       {
          "data": [
              {
               "id": 1002,
               "createdBy": "Admin",
               "creationDate": "02-01-2019 17-40-59",
               "lastModifiedBy": "Admin",
               "lastModifiedDate": "02-01-2019 18-24-59",
               "firstName": "Updated Name",
               "lastName": "Surname",
              "gender": "Female",
              "birthDate": "17-03-1990",
              "phoneNumber": "958-143-9304",
              "email": "updatedemail@mail.com",
              "active": false,
              "contracts": [
                {
                    "id": 1001,
                    "createdBy": "Admin",
                    "creationDate": "02-01-2019 17-52-50",
                    "lastModifiedBy": "Admin",
                    "lastModifiedDate": "02-01-2019 17-56-07",
                    "startDate": null,
                    "endDate": null,
                    "credit": null,
                    "packageId": null,
                    "clientId": 1002,
                    "active": true,
                    "cards": []
                }
            ]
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

To assign another contract

> method: `PUT`  
uri: `/contracts/{contractId}/client/{clientId}`  
accept: nothing

this will add a contract to the list of clients contracts.

If you want to change a contract? for example assign contract with id = 1002 instead of contract with id = 1001, first you need to delete contract with id = 1001 by

> method: `DELETE`  
uri: `/contracts/{contractId}/client/{clientId}`  
accept: nothing  

and then assign new contract.

## Delete

> method: `DELETE`  
uri: `/clients`  
accept: List

      [
        {
            "id": 1002
        },
        {
            "id": 1003
        }
      ]

Success Response:

* Code: 200 Ok
* Content:
       (nothing)



> method: `DELETE`  
uri: `/clients/{clientId}`  
accept: nothing

Success Response:

* Code: 200 Ok
* Content:
       (nothing)

Error Response:

* Code: 404 Not Found
* Content:

      {
        "timestamp": "02-01-2019 18-34-11",
        "message": "Cant find client with id=1009",
        "details": "uri=/clients/1009"
      }