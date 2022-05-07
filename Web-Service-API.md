## Overview
Provides a service for laptop stores to manage a store's database that will store information of customers who bought the store's laptops and store their laptop specifications.
## Common Components  
### commonly accepted content-types for representations of data
`Content-Type: application/json`
`Accept: application/json`
### Request header  
`Authorization: Bearer {token}`  
### Status Code
|Status code    |Default Message|Meaning|
|---------------|---------------|-------|
|2xx Succesful  |               |       |
|200            |OK             |The client's request was successful and the server's response contains the requested data.|
|201            |Created        |A resource has been created on the server, presumably in response to a client request.|
|4xx Client Error|              |       |
|400             |Bad Request   |The server could not understand the request, probably due to a syntax error.|
|401             |Unauthorized  |The request lacked proper authorization.|
|404             |Not Found     |The requested resource was not found or is not available.|
|5xx Server Error|              |       |
|500             |Internal Server Error|An unexpected error occurred inside the server that prevented it from fulfilling the request.|
## API
### URL
`https://laptop-store/api/`
### GET  
### **get all customer**      
HTTP request: `GET laptop-store/api/customer/get_all_customer`   
Response: status code `200` and a list of customer JSON objects.  
Example Request:
```cmd
curl -X GET https://laptop-store.com/api/customer/get_all_customer 
```      
Response body:    
```JSON
[
  {
    "id":1,
    "firstname":"Amelia",
    "lastname":"Harris",
    "gender":"Female",
    "laptop_id":27
  },
{
    "id":2,
    "firstname":"Fiona",
    "lastname":"Anderson",
    "gender":"Female",
    "laptop_id":40
  },
  ...
]
```
### **get customer by id**    
HTTP request: `GET laptop-store/api/customer/get_by_id/{id}`    
Response: status code `200` and a customer JSON object.      
Path Parameter:`(int) id: laptop identification number`    
Example Request:
```cmd
curl -X GET https://laptop-store.com/api/customer/get_by_id/1
```   
Response body:    
```JSON
[
  {
    "id":1,
    "firstname":"Amelia",
    "lastname":"Harris",
    "gender":"Female",
    "laptop_id":27
  }
]
```
### **get all laptop**      
HTTP request: `GET laptop-store/api/laptop/get_all_laptop`   
Response: status code `200` and a list of laptop JSON objects.  
Example Request:
```cmd
curl -X GET https://laptop-store.com/api/laptop/get_all_laptop 
```      
Response body:    
```JSON
[
  {
    "id":1,
    "company": "Apple",
    "product": "MacBook Pro",
    "type_name": "Ultrabook",
    "screen_size_inches": 13.3,
    "screen_resolution": "IPS Panel Retina Display 2560x1600",
    "CPU": "Intel Core i5 2.3GHz",
    "ram": "8GB",
    "memory": "128GB SSD",
    "GPU": "Intel Iris Plus Graphics 640",
    "operating_system": "macOS",
    "weight": "1.37kg",
    "price_euros": 1339.69
  },
  {
    "id": "2",
    "company": "Apple",
    "product": "Macbook Air",
    "type_name": "Ultrabook",
    "screen_size_inches": 13.3,
    "screen_resolution": "1440x900",
    "CPU": "Intel Core i5 1.8GHz",
    "ram": "8GB",
    "memory": "128GB Flash Storage",
    "GPU": "Intel HD Graphics 6000",
    "operating_system": "macOS",
    "weight": "1.34kg",
    "price_euros": "898.94"
  },
  ...
]
```
### POST
### Sign in
HTTP request: `POST laptop-store/api/user/sign-in`  
Response: status code `200` and with the token for access.     
Example Request:  
```cmd
curl -X POST https://laptop-store.com/api/buy-laptop/ \
-H 'Accept: application/json' \
-H 'Authorization: Bearer {ACCESS_TOKEN}' \
-H 'Content-Type: application/json' \
-d '{
      "username":"Jakarin123",
      "passworde":"Chujan456"
}'
```
Response body:    
```JSON
{
 "data":{
        "userID":1,
        "token":"token"
       }
}
```

### Buy the Laptop  
HTTP request: `POST laptop-store/api/buy-laptop/`  
Response: status code `200` and an empty JSON object.          
Example Request:  
```cmd
curl -X POST https://laptop-store.com/api/buy-laptop/ \
-H 'Accept: application/json' \
-H 'Authorization: Bearer {ACCESS_TOKEN}' \
-H 'Content-Type: application/json' \
-d '{
      "firstname":"Jakarin",
      "lastname":"Chujan",
      "gender":"male",
      "laptop_id":51
}'
```
 
Response body:    
```
{}
```
### Add Laptop  to the database
HTTP request: `POST laptop-store/api/add-laptop/`   
Response: status code `200` and an empty JSON object.       
Example Request:  
```cmd
curl -X POST https://laptop-store.com/api/add-laptop/ \
-H 'Accept: application/json' \
-H 'Authorization: Bearer {ACCESS_TOKEN}' \
-H 'Content-Type: application/json' \
-d '{
    "company": "Apple",
    "product": "MacBook Pro",
    "type_name": "Ultrabook",
    "screen_size_inches": 13.3,
    "screen_resolution": "IPS Panel Retina Display 2560x1600",
    "CPU": "Intel Core i5 2.3GHz",
    "ram": "8GB",
    "memory": "128GB SSD",
    "GPU": "Intel Iris Plus Graphics 640",
    "operating_system": "macOS",
    "weight": "1.37kg",
    "price_euros": 1339.69
  },'
```
Response body:  
```
{}
```
