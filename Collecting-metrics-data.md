You must collect metrics data to manage and monitor the performance of devices and services. To accomplish this task, you can configure and use device profiles to define the specific metrics that the hEdge IoT Platform framework must collect from the devices. 
## To collect, manage, and derive insights from metric data
1. Create profiles describing the devices connected to the hEdge IoT Platform environment.
2. Specify the metrics, including names, data types, and additional properties.
3. To create a device profile, see Managing device profiles. 
4. Define the metrics in the device profiles by specifying the following information:
   * **Metric name**: A unique identifier for the metric.
   * **Data type**: The type of data the metric represents. For example, int, float, string.
   * **Unit of measurement**: The unit in which the metric is measured. For example, degrees Celsius, meters.
   * **Other relevant properties**: Any additional properties or metadata associated with the metric.
5. Use REST API to ingest data from various devices into your system.
6. Provision of the devices based on the created device profiles.
During this process, the hEdge IoT Platform environment establishes communication with the devices and prepares to collect metric data.
Devices transmit metric data to the hEdge IoT Platform environment.
7. You can generate the events by using the rule editor and Machine Learning.
You can build the workflow on the event by using the workflow builder.

**Important**: As the number of connected devices and the volume of metric data increase, you must consider scaling the infrastructure to handle the growing demands. This process might involve deploying additional instances of hEdge IoT Platform nodes or scaling up the pods for services on the hEdge IoT Platform core.

