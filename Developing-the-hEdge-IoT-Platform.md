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

## Supported HTTP methods
The API supports standard HTTP methods such as POST to create new resources. These HTTP methods provide a standardized way for clients to interact with a REST API and perform various operations on resources.
The following list provides the standard HTTP methods for a REST API:
* POST: It is used for submitting data to be processed, typically creating a new resource on the server.
* PUT: It is used for updating or creating a new resource if it does not exist. It replaces the entire resource if it already exists.
* PATCH: It is similar to PUT but is used for applying partial modifications to a resource. It updates the fields provided in the request.
* GET: It is used to retrieve data from the server and request information about a resource or a collection of resources.
* DELETE: It is used for requesting the removal of a resource on the server. It performs the deletion of the specified resource.

## Access and authentication for the REST API
To get started with the hEdge IoT Platform REST API, you must:
1. Obtain API Credentials: Contact your Helix Edge administrator to obtain the necessary API credentials, including API keys or tokens.
2. Read the API Documentation: Familiarize yourself with the API documentation, which provides detailed information about available endpoints, request formats, and response structures.
3. Make API Requests: Start making API requests by using tools like curl, Postman, or by integrating the API into your applications.

## Adding contextual data with the REST API
Contextual data plays a vital role in enhancing the intelligence and functionality of IoT devices. This section explains how to add contextual data to hEdge IoT Platform devices. You can access insights in Dashboards, which allow the development of rules and machine learning models.

### What is contextual data?
Contextual data refers to additional information that provides a broader understanding of the circumstances or environment in which something exists. In hEdge IoT Platform, contextual data enhances the interpretation of metrics, events, or actions by providing relevant details about the surroundings, conditions, or configurations.
With contextual data, you analyze the information devices generate for better decision-making and insights into the overall operational context.
The examples of contextual data in the context of hEdge IoT Platform might include: 
* Location information
  * Latitude and longitude of the device.
  * Geographical address or region.
* Environmental conditions
  * Temperature and humidity levels.
  * Atmospheric pressure.
  * Presence of specific gases or pollutants.
* Device metadata
  * Serial number or unique identifier.
  * Firmware version.
  * Device type or model  * 
* Operational context
  * Current mode or status of the device.
For example, operational, standby, and maintenance.
  * Power source information. 
For example, battery level, plugged into the mains. 
* Time-related data
  * Time stamps indicate when a specific event or metric was recorded.
  * Time zone information.
* Usage patterns
  * Historical data on device usage or patterns.
  * Peak usage times or intervals.  * 
* Security and access information
  * User access logs or details.
  * Security protocols or encryption methods in use.

**Important**: Exercise caution when creating contextual attributes. After you create contextual attributes, do not alter the attribute name. Changing the contextual attribute name post-metric ingestion with the old name might result in unforeseen behavior and system failures. Previous metrics were enriched with a distinct name, and when new metrics are introduced, the system applies a new name. Such changes can disrupt integrations in other areas of the system, including Machine Learning algorithms, rules engines, and other functionalities.

### Preparing an API request
Before ingesting contextual data, prepare an API request by using the Curl tool or other programming languages capable of making HTTP requests.
Here is an example by using the curl tool:
<img width="1509" height="291" alt="image" src="https://github.com/user-attachments/assets/d83981af-917a-467e-981b-24a196423a32" />
* Replace the URL in the API request with the appropriate hEdge IoT Platform installation endpoint.
* Make sure that the Authorization header is set.
The SSO will be integrated in the future version.
* Make sure that the authorization method is configured accordingly.

Include the contextual data specific to your use case in the API request payload (the data part). In the example above, we included data related to a vehicle's fuel refill:
* last_refilled_qty_liters represents the quantity of fuel in liters from the last refill.
* last_refilled_date indicates the time stamp of the last refill.
* last_refilled_cost_inr specifies the cost of the last refill in Indian Rupees (INR).

### Sending the API request
Run the curl command or make the corresponding API call by using your chosen programming language. This request sends the contextual data to hEdge IoT Platform for ingestion.
The authorization method might vary depending on your system's integration with BMC Helix Single Sign-On. Contact your system administrator or support team for assistance if you require a programmatic way to ingest data or have specific authentication requirements.
Currently, we support basic authorization. The SSO will be integrated in the future version.

### API - Retrieve contextual data

**GET/contextual_data**

**Request URL**

http
GET {{hedgeURL}}/hedge/api/v2/metadata/device/biz/{{deviceName}}

**API request example**

**Example request URL**

bash
curl --location --request GET '{{hedgeURL}}/hedge/api/v2/metadata/device/biz/{{deviceName}}' \
--header 'Authorization: Basic YWRtaW46YWRtaW4='

In this example:
* Replace {{hedgeURL}} the placeholder with the appropriate URL or IP address where hEdge IoT Platform is hosted.
* Replace {{deviceName}} the placeholder with the name or identifier of the specific device instance to retrieve contextual data.
* Include the necessary Authorization header. You must configure this header based on your system's authentication mechanism, such as Basic Authentication.

**Response**
After successful integration, the device sends the contextual data to hEdge IoT Platform, which is integrated with the field names in the device profile. 


## API - Ingest data from various devices
This API provides a straightforward method for sending device-related metrics, such as fuel pump data, to your server.

Make sure to provide the required parameters in the request body and set the appropriate headers. The curl example demonstrates a typical API call for sending device metrics. Before you run an endpoint, you must authenticate yourself. 

**POST/metrics**

**Request URL**

http://<localhost>:<Port Number>/api/v2/device/metrics

**API request example**

**Example request URL**

bash
curl -X POST http://localhost:54444/api/v2/device/metrics -d '{"key": "value"}' -H 'Content-Type: application/json'

In this example, replace {"key": "value"} it with your JSON payload or data you want to send in the request body. The -H 'Content-Type: application/json header specifies that the content being sent is in the JSON format. You must adjust the payload according to your API requirements. This way, you can make the POST call more generic and adaptable to different scenarios.

**Request header**

Content-Type: application/json

**Parameters**

* profileName: Not mandatory
  * Located in: query
  * Description: The profile name is associated with the device.
  * Schema: string
* deviceId: Not mandatory
  * Located in: query
  * Description: This parameter is auto-generated and a unique identifier of the device.
  * Schema: string
* deviceName: Not mandatory 
  * Located in: query
  * Description: The name or identifier of the device. Use this parameter for all APIs.
This parameter is unique across all nodes.
  * Schema: string
* isEvent: Not mandatory 
  * Located in: query
  * Description: Indicates whether the data represents an event (true) or not (false).
  * Schema: boolean
* metrics: Not mandatory
  * Located in: query
  * Description: An array of metric objects, each containing the following fields:
    * name (string): The name of the metric.
    * value (number): The value of the metric.
    * origin (number): The microsecond time stamp when the metric data was recorded.
  * Schema: array

**Example request body**
<img width="1466" height="556" alt="image" src="https://github.com/user-attachments/assets/97241634-cb59-4304-b564-f609e4da331b" />

**Example request with cURL**
<img width="1475" height="580" alt="image" src="https://github.com/user-attachments/assets/6507b466-2a9d-40aa-865d-23a19aa7b51d" />

**Response**

The API responds with an appropriate HTTP status code to indicate the success or failure of the request. A successful response has a status code of 200 OK.
<img width="1480" height="97" alt="image" src="https://github.com/user-attachments/assets/0acb027d-aba0-4545-adf5-4eeee97db9e1" />

## Accessing API by using Swagger UI

You can use an Application Programming Interface (API) by executing API requests using Swagger. Swagger UI allows visualizing and interacting with the API’s resources without any implementation logic in place. It is automatically generated from your OpenAPI specification, and the visual documentation makes it easy for back-end implementation and client-side consumption.

### Important considerations
* Be careful when using POST, PUT, PATCH, or DELETE requests. These operations modify data on the server. Double-check your parameters and request body before executing these types of calls, especially in a production environment. Recommend testing on a development or staging environment first.
* If you make too many requests in a short period, you might receive a 429 Too Many Requests error. 
* Learn to interpret the HTTP status codes and error messages that the API returns. This helps you to trouble shoot problems.
* Swagger UI includes schemas at the bottom of the page. These define the structure of the data used in request and response bodies. Refer to these schemas to understand the expected data format.

### Before you begin
* URL of the hEdge IoT Platform core node.  
* Connected to the same network with appropriate firewall rules configured, or use a VPN if necessary.
* Depending on the platform, you might authenticate before executing swagger requests. Consult your administrator to determine the required authentication method.

### To access hEdge APIs through Swagger UI
1. Launch your preferred web browser.
2. In the web browser address bar, enter the URL of your core node followed by /swagger/index.html. For instance, in http://xxx-aus-wxrld7:8000/swagger/index.html. xxx-aus-wxrld7:8000 is the URL of the core node. 
Replace with your core node URL.
3. Press Enter.
You see a page titled Hedge Edge API as follows:
<img width="1128" height="642" alt="image" src="https://github.com/user-attachments/assets/153fccc3-52ba-4512-a0d5-3163aeabf9f1" />

The page lists the available API endpoint categories for API calls. These APIs are grouped by functionality, such as Devices, Alerts, or Users.
<img width="1908" height="891" alt="image" src="https://github.com/user-attachments/assets/d2484f70-f394-4796-bb81-b65c2baf7182" />

4. Click the name of an API request to expand it. For example, click GET /api.v3/deviceinfo/device/name/{deviceName} Get Complete Device Info to expand it. The system reveals details about that specific API call. Each request has a description explaining its purpose.
5. In the Parameters section, observe for the following: 
   * Path Parameters: Parts of the URL that specify a particular resource, for example /devices/{deviceId} where {deviceId} is a path parameter.
   * Query Parameters: Optional parameters are added to the URL after a ?, for example /devices?status=active.
   * Request Body: For POST, PUT, and sometimes PATCH requests, this field describes the data you must send in the body of the request in JSON format. Swagger UI often shows you the expected data structure, such as the schema.
   * Headers: Custom request headers.
6. (Optional) In case the Authorize button is present, perform the following steps. 
   1. On the top left corner of the Swagger UI, click Authorize.
   2. Select the appropriate authentication method that the hEdge IoT Platform instance uses.
   3. Enter the required credentials.
   4. Click Authorize. The system authorizes you to make API calls. If there are multiple security schemes, you must approve each one.
   5. Click Close.
7. Select an API request to test, for example, a GET request to retrieve data, and perform the following steps:
   1. In the expanded endpoint section, click Try it out.
   2. If the endpoint requires parameters such as path, query, or body, enter the appropriate values in the provided fields. Swagger UI provides helpful input validation and suggestions based on the API definition.
   3. Click Execute. The system returns with the request. The following table describes the parameters:
      * Curl Command: Swagger UI shows you the equivalent curl command that was executed. This is useful for scripting or debugging.
      * Request URL: The full URL used for the request.
      * Response Code: The server returns the HTTP status code. For example, 200, 404, and so on.
      * Response Body: The server returns the data in JSON format. The body is the data you requested.
      * Response Headers: The server returns the HTTP headers.
8. Click the lock icon to log out.












