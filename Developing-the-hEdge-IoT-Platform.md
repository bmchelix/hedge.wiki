With hEdge IoT Platform, you can manage and analyze data from various sources. To interact programmatically with the hEdge IoT Platform environment, you can use the REST API. This section introduces the REST API that hEdge IoT Platform provides, outlining the key concepts and functionalities for using these APIs. The hEdge IoT Platform REST API provides a programmatic interface to the hEdge IoT Platform.
As an administrator, use REST APIs to perform the following tasks:
* Adding contextual data with the REST API
* Ingesting data from device services with the REST API

## API Base URL
The API base URL consists of: <Scheme>://<Your hEdge IoT Platform URL>/<BasePath>/<EndpointPath>
The following example displays the URL components:
<img width="1170" height="204" alt="image" src="https://github.com/user-attachments/assets/c29a5b13-dca0-4706-a8a7-023662ff6d66" />

* Method: The required HTTPS method (also known as operation or verb) tells the web service about the type of operation you are requesting. The supported endpoints use the GET, POST, PUT, and DELETE methods.
* Scheme: Protocol used by the API to transmit a request. HTTP is the supported protocol for all the endpoints.
* Your URL: Product URL that you have configured.
* Base path: URL prefix used by all the API paths. Starts with a leading slash (/). The base path helps the web service identify the correct resource for running the API. This path also includes the API version. 
* Endpoint path: This path is specific to the particular endpoint you want to run. Depending on the endpoint type, it might include query parameters that can help identify the resource selection criteria.

## Supported HTTP status codes
* Code: 200
  * Value: OK
  * Description: The operation is successful.
* Code: 400
  * Value: Bad request
  * Description: The request is invalid.
* Code: 404
  * Value: Not found
  * Description: This status code is used when a resource does not exist.
* Code: 401
  * Value: Unauthorized access
  * Description: The authentication failed for the user.
* Code: 403
  * Value: Forbidden
  * Description: The user is not allowed to operate.
* Code: 500
  * Value: Application server error
  * Description: An error has occurred on the server.


