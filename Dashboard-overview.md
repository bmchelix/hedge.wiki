The dashboard is a central hub for data insights and license management. With dashboards, you can perform the following steps:
Build a dashboard and combine data from different sources into reports. 
Use the metering dashboard to view the usage of license entitlements from various sources. 

## Creating dashboards and visualizing data
You can leverage Dashboards to observe data from hEdge IoT Platform and create interactive hEdge IoT Platform dashboards. With Dashboards, you can generate unified reports and consolidate data views
Perform the following teps to create a dashboard:
1. On the hEdge IoT Platform page, select Dashboard > Dashboard Builder.
2. On the top-right corner of the Dashboards home page, select New > New Panel.
3. In the New Panel pane, select Add > Visualization.
4. In the Query section, use the following steps:
   1. From the Data source list, make sure that the data source is set to Metrics or Event for your dashboard.
   2. (Optional) Use Query Inspector to inspect and verify your query.
   3. Select an appropriate query type from the Query type list, for example, Metric.
   4. From the Source list, select an appropriate source, for example, Monitor.
   51. From the Metrics browser list, select the metrics to view.
   6. You can select combinations of metrics from hEdge IoT Platform for comparison. 
   7. Repeat Step 4(a) through 4(e) to add multiple queries to the panel.
5. Click Use Query.
The dashboard displays the selected metrics graphically.
6. In the Save Dashboard panel, enter a name in the Dashboard name field.
7. Click Save.

## Installing the predefined telemetry, device, and events dashboards in Grafana
This procedure simplifies the deployment of essential monitoring dashboards, providing insights into telemetry, device status, and events. This procedure also ensures the efficient use of Grafana to visualize key metrics and operational data in the hEdge IoT Platform ecosystem.

hEdge provides the following out-of-the-box dashboards:
* Devices: Provides a summary of the device and profiles.
* Telemetry: Provides the number of messages ingested in the system and the number of ML training.

Perform the following steps to build a dashboard:
1. On the hEdge IoT Platform page, select Dashboard > Dashboard Builder.
2. On the top-right corner of the BMC Helix Dashboards home page, select New > New Panel.
3. In the New Panel pane, select Add > Visualization.
4. In the Query section, use the following steps:
   1. From the Data source list, make sure that the data source is set to Metric or Event for your dashboard.
   2. (Optional) Use Query Inspector to inspect and verify your query.
   3. From the Metrics browser list, select the metrics to view.
   4. You can select combinations of metrics from hEdge IoT Platform for comparison. 
   5. Repeat Step 4(a) through 4(c) to add multiple queries to the panel.
5. Click Use Query.
6. The dashboard displays the selected metrics graphically.
7. In the Save Dashboard panel, enter a name in the Dashboard name field.
8. Click Save. 

hEdge provides the following data sources:
* Metrics: This data source provides timeseries data that includes metric data collected from devices as well as the predictions from ML.
As with timeseries data, you can use promQL to enter your query. Few of the labels are always available for any metric and this includes deviceName, profileName, host, model, manufacturer, labels. Other labels get added if the device has it as attribute or context data.
Here is an example query:
{__name__=~"TurbinePower|TurbinePower_max|TurbinePower_min", deviceName="AltaNS12",host="xxx.yyy.com",profileName="WindTurbine",model="Model SX"}
* Events: This datasource provides event data. Use lucene query to build the query.
Some of the key fields that are present includes name, msg, device_name, profile_name, created, modified, status, event_type, additional_data.<metricName or device attribute>
Name is the event name ( eg HighTemperature) while msg is the actual event message that typically we will use to display to end user.
Example query:
event_type:Anomaly AND status:Open

## Metering dashboard
Metering tracks the usage of license entitlements from various sources, such as metrics ingested into the edge nodes, machine learning modules, and contextual data ingestion APIs.

The following measurements are available in metering: 
* Messages
* Machine learning training time
* Contextual data
By tracking these measurements, hEdge IoT Platform generates metering dashboards, which are used to track the actual usage of license entitlements.

To view the metering dashboard, on the hEdge IoT Platform page, select Dashboards > Metering.
The hEdge License Metering dashboard displays license entitlement usage statistics, including Messages, Machine Learning Training, and Contextual Data.

The following figure shows the metering dashboards with all license entitlements including the filtering toolbar and the component panels such as Messages, Machine Learning Training, and Contextual Data. 
<img width="824" height="398" alt="image" src="https://github.com/user-attachments/assets/1bf9d5e0-b619-4c6e-826f-8816ee75265a" />

### Filtering toolbar
With the filtering toolbar, you can customize your views of the hEdge IoT Platform metering data to gain insights into specific aspects of the license entitlements usage statistics, such as Messages, Machine Learning Training, and Contextual Data for selected nodes.
<img width="752" height="50" alt="image" src="https://github.com/user-attachments/assets/8c9970bb-67b1-4b6e-9eb1-7f1b4a42dbcd" />

List of filters with description:
* Filter by node: The Filter by Node list is present on the top-left of the toolbar. You can choose one or more nodes to verify the license entitlement usage statistics, including Messages, Machine Learning Training, and Contextual Data. The nodes are differentiated with color codes at the bottom of the Messages graph. 
<img width="156" height="30" alt="image" src="https://github.com/user-attachments/assets/a6ee7cb3-7ffd-4d05-92d3-88c465534358" />

The following filter options are available:
   * All: This option displays data aggregated from the selected hEdge IoT Platform environment nodes for the selected message type, machine learning training, and data. 
   * Selected: This option displays specific nodes you select from the list allowing you to view the statistics for the selected message type, machine learning training, and data.
* dfdf




