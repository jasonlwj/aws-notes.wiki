# API Gateway

Expose HTTPS endpoints to define a RESTful API.

API Gateway limits the steady-state request rate to 10,000 requests per second, and the maximum concurrent requests supported is 5000 requests across *all* APIs on an AWS account. Exceeding this limit results in a **429 Too Many Requests** error.

## Importing APIs
The **API Gateway Import** feature can import an API from an external Swagger v2.0 definiton file. This can be done via the AWS Console or through a HTTP request; a POST request with the Swagger definition in the payload will create a new API, and a PUT request will update an existing API.
