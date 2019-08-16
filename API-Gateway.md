# API Gateway

Expose HTTPS endpoints to define a RESTful API.

## Importing APIs
The **API Gateway Import** feature can import an API from an external Swagger v2.0 definiton file. This can be done via the AWS Console or through a HTTP request; a POST request with the Swagger definition in the payload will create a new API, and a PUT request will update an existing API (Change mode query parameter to select either overwrite or merge API). 