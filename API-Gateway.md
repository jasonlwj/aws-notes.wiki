# API Gateway

A Fully-managed service for creating and maintaining REST and WebSocket APIs. API Gateway is serverless. API Gateway can also be configured as a SOAP Webservice passthrough (this is some ancient tech right here).

API endpoints can be cached to accommodate for frequent similar requests.

# Creating a REST API
The **API Gateway Import** feature can import an API from an external Swagger v2.0 definiton file. This can be done via the AWS Console or through a HTTP request; a POST request with the Swagger definition in the payload will create a new API, and a PUT request will update an existing API.

# Deploying a REST API
## Stages
A *stage* is a named reference for a version of a deployed API. 

## API Caching
When *API Caching* is enabled, API Gateway caches endpoint responses for a specified TTL period (default 3600s). When a request is made to the API, API Gateway responds by looking up the endpoint response from the cache instead of making a request to the endpoint.

A client can invalidate an existing cache entry and reload it from the integration endpoint to receive the latest data, by having the `Cache-Control: max-age=0` header in the request. The client requires an IAM policy to allow the `execute-api:InvalidateCache` action on the API method.

## Throttling
Default limits for API Gateway are 10,000 requests per second or 5000 concurrent requests across *all* APIs on an AWS account. Exceeding this limit results in a **429 Too Many Requests** error.

## Importing APIs

