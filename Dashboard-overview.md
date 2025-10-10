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

The following options are available:
      * All: This option displays data aggregated from the selected hEdge IoT Platform environment nodes for the selected message type, machine learning training, and data. 
      * Selected: This option displays specific nodes you select from the list allowing you to view the statistics for the selected message type, machine learning training, and data.

* IOT Messages Type: The IOT Messages Type list filters the message type for the selected ML training jobs.  
<img width="264" height="30" alt="image" src="https://github.com/user-attachments/assets/4582b1bc-d0d1-4ae5-a16c-8f8bbf056a38" />

The following options are available:
      * Metric Count: This option provides a simple count of metric messages for selected nodes.
      * Metric IoT Message Count: This option offers a more granular view, counting individual messages related to IoT metrics for selected nodes.
      * Command Count: This option gives a general count of command-related messages for selected nodes.
      * Command IoT Message Count: This option looks more detailed, counting individual messages linked to IoT commands for selected nodes.

* ML Training Minutes: The ML Training Minutes list displays the machine learning training tasks conducted with their status. The system factors the Completed and the Cancelled tasks as license usage. 
<img width="247" height="30" alt="image" src="https://github.com/user-attachments/assets/467dbe36-98ac-48f1-bbc2-cd978813c47d" />

The following options are available:
      * Completed: This option displays the total time spent on ML training jobs that finished successfully for selected nodes.
      * Canceled: This option displays the time spent on ML training jobs that were intentionally stopped before completion.
      * Terminated: This option displays the time spent on ML training jobs that were prematurely ended by the system or an external factor, for example, due to an error or resource issue.
   * Failed: This option displays the time spent on ML training jobs that encountered errors and did not complete successfully.

### Panels is the Metering dashboard
The following list describes the panels in the Metering dashboard:
* Messages: A message is a metric or command sent between IoT devices and a service. The message can be sent from an IoT device to the service (for example, a sensor sending a temperature reading) or from a service to the IoT device (for example, the service sending a configuration setting to an IoT device). Each message has a limited size of 100 bytes. If an instruction or piece of information is too long to fit in one message, it gets split into multiple messages.
<img width="1846" height="261" alt="image" src="https://github.com/user-attachments/assets/c0957e01-6fab-442e-a1bd-e2ad3f5d0d05" />
In this illustration, the Total Message label on the left side of the Dashboard pane displays the messages received by the system from IoT devices over a period. On the right side of the Dashboard pane, the y-axis represents the total messages received, and the x-axis represents the total message timeframe. The legend items at the bottom of the chart are visual representations of selected nodes. The graph displays the metrics count for selected nodes, each with a unique color code.

* ML training time: The ML Training Time dashboard tracks customers' time to train their models on BMC's standard training instance. It tracks resource usage and bills based on the training time. The dashboard also provides additional information about completed versus canceled, terminated, or failed training, allowing you to make inferences.
<img width="1844" height="269" alt="image" src="https://github.com/user-attachments/assets/0947ea0e-dd20-4200-b810-9b68eef79505" />
In this illustration, the Total Training (Completed + Canceled) label displays the time spent on training machine learning models for a period, including the canceled sessions. The y-axis represents the training time, and the x-axis represents the timeframe. The legend items at the bottom of the chart are visual representations of selected nodes. The graph displays the total time spent to complete the ML training for the selected node with a unique color code.

* Contextual data ingested: Contextual Data refers to information that provides additional context or meaning to other data points. It includes location data, user demographics, sensor readings, or other relevant details that enhance understanding. You can track the contextual data generated and transmitted to understand usage patterns and optimize data collection processes.
<img width="1831" height="269" alt="image" src="https://github.com/user-attachments/assets/6e3bd2f3-8dce-483c-bb86-260736a5e27d" />
In this illustration, The Total Data label is on the left side of the Dashboard pane. The graph displays the contextual data transmitted to the Subscription Services for the selected period. On the right side of the Dashboard pane, the y-axis represents the Contextual Data Ingested, and the x-axis represents the timeframe. The legend items at the bottom of the chart are visual representations of selected nodes. The graph displays the total contextual data ingested for selected nodes with unique color codes.

Each legend item has a unique color to highlight a node from a specific data series.

## To view the metering data by time interval
**Important**: The Time Interval setting only impacts the graphs displayed on the right-hand side. Totals for the last year (shown on the left) remain unchanged regardless of the selected time interval.

1. Go to Dashboard > Metering.
2. In the menu bar, click the Time Interval icon.
3. From the Time Interval panel, do one of the following:
   * Select a pre-defined time interval from the time picker list; for example, select Last 15 minutes to automatically populate the From and To text boxes.
   * Select a start and end time for the timeframe by using the following steps:
      1. In the From text box, enter the starting date and time for the desired timeframe.
      2. In the To text box, enter the ending date and time for the desired timeframe.
      3. Click Apply Time Range.
The system automatically refreshes the graphs on the dashboard to display data for the selected timeframe. The graph offers an interactive zoom feature. You can hold your mouse cursor over an area to expand it for a closer look.

## Setting the auto-refresh rate
Setting an auto-refresh rate refers to configuring a system or application to automatically refresh its metering data at regular intervals without requiring manual intervention.
Perform the following steps to set an auto-refresh rate:
1. Go to Dashboard > Metering.
2. From the menu, click the Auto Refresh Interval icon.
3. From the Auto Refresh Interval icon, select the time interval to refresh.

## Using interactive features in the chart panel
The following are the interactive features supported for the legend items at the bottom of the chart:
* Using a specific node
* Changing a legend color

### To use a specific node:
1. Go to the Chart
2. Click a specific label of a legend item.
The chart displays the corresponding node in the Chart panel.

### To change the legend color
1. Go to the Chart panel
2. Click a specific legend color.
The chart displays the color palette.
3. Select an appropriate color for the node.
The corresponding node changes the color of the Chart panel.











