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


