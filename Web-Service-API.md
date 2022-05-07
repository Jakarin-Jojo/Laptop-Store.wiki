## Overview
Provides a service for laptop stores to manage a store's database that will store information of customers who bought the store's laptops and store their laptop specifications.
## Common Components  
### commonly accepted content-types for representations of data
`Content-Type: application/json`
### Request header  
`Authorization: Bearer token`  
### Status Code
|Status code    |Default Message|Meaning|
|---------------|---------------|-------|
|2xx Succesful  |               |       |
|200            |OK             |The client's request was successful and the server's response contains the requested data.|
|201            |Created        |A resource has been created on the server, presumably in response to a client request.|
|4xx Client Error|              |       |
|400             |Bad Request   |The server could not understand the request, probably due to a syntax error.|
|404             |Not Found     |The requested resource was not found or is not available.|
|5xx Server Error|              |       |
|500             |Internal Server Error|An unexpected error occurred inside the server that prevented it from fulfilling the request.|
## API
### GET  
### **get all customer**      
HTTP request: `GET /api/laptop-store/customer/get_all_customer`   
Response: status code `200` and a list of a customer JSON objects.  
Example Request:`GET /api/laptop-store/customer/get_all_customer`      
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
HTTP request: `GET /api/laptop-store/customer/get_by_id/{id}`    
Response: status code `200` and a customer JSON object.      
Path Parameter: `(int) id: laptop identification number`    
Example Request:`GET /api/laptop-store/customer/get_by_id/1`    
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
### Buy the Laptop  
HTTP request: `POST /api/laptop-store/buy/`    
Json body parementer:``  
Example Request:`GET /api/laptop-store/customer/get_by_id/1`  
Response body:  
```JSON
{}
```