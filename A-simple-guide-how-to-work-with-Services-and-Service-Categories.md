## How to create a Service Category


* `post "/service_categories"`  

`[  
        {
            "title": "New Service Category 1",
            "active": true,            
        },
        {
            "title": "New Service Category 2",
            "active": false,            
        },
        {
            "title": "New Service Category 3",
            "active": true,            
        }
]`
this will return you created entities with serviceCategoryId, if you want to add services, remember this
* you can add existing services to this service category
if you want to add 1 service, do `put "/{serviceCategoryId}/service/{serviceId}"`
if you want to add several services, do `put "/{serviceCategoryId}/services"`
`[  
        {
            "id": 1          
        },
        {
            "id": 2          
        },
        {
            "id": 3          
        }
]`

this actions will result in 

## How to get Service Category

***
You can choose appearences of what you want to get
* `get "/service_categories"` will return you everything
* `get "/service_categories/short"` will return you shortend data
* `get "/service_categories/ids"` will return only ids

Also, you can search like this
* `get "/service_categories?search=spa"` -this will return every service category that contain "spa" in any field
* `get "/service_categories?active=true&title=studio"` - this will return every active service category which contains "studio" in title

You can get entity by id: `get "/service_categories/{serviceCategoryId}"