## Overview
Provides a service for laptop stores to manage a store's database that will store information of customers who bought the store's laptops and store their laptop specifications.
## Common Components  
### Status Code
|Status code    |Default Message|Meaning|
|---------------|---------------|-------|
|2xx Succesful  |               |       |
|200            |OK             |The client's request was successful and the server's response contains the requested data.     |
|4xx Client Error|              |       |
|400             |Bad Request   |The server could not understand the request, probably due to a syntax error.|
|404             |Not Found     |The requested resource was not found or is not available.|
|5xx Server Error|              |       |
|500             |Internal Server Error|An unexpected error occurred inside the server that prevented it from fulfilling the request.|