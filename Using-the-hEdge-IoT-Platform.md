This section provides a comprehensive guide to effectively leveraging the hEdge IoT Platform. You will find step-by-step instructions and practical tips for managing devices, harnessing machine learning capabilities, effectively managing rules, building robust workflows, and understanding the key features of the platform's dashboards.

**Key areas covered**
* Learn how to efficiently manage your connected devices, including their discovery, onboarding, configuration, and monitoring. 
* Explore how to use AI/ML models for predictive maintenance, anomaly detection, and performance optimization. 
* Understand how to define and manage rules within the platform. You can create and configure rules to automate tasks, trigger actions, and ensure optimal system performance. 
* Learn how to design and implement effective workflows within the platform. Discover best practices for building automated processes that streamline operations and improve efficiency. 
* Gain a comprehensive understanding of the platform's dashboards. Learn how to interpret key performance indicators, identify trends, and gain valuable insights into your system's health and performance.

## Managing device profiles
Device profiles are used to organize and manage different types of IoT devices. Each device profile stores important details about a device, such as its settings and other relevant information. Use device profiles to simplify how you manage these devices. They offer a consistent way to group, monitor, and control devices across different areas, making it easier for those in charge to handle the devices connected to the hEdge IoT Platform.

You can set up and adjust device profiles by making operations smoother, using resources better, and simplifying maintenance tasks. When you look at the device profile page, you will see a list of profiles and their features. Each profile has settings, including useful information from the manufacturer. After you create a device profile, you can connect it to devices, creating a system that makes managing them more organized and efficient.

**Workflow for creating a device profile**
<img width="749" height="278" alt="image" src="https://github.com/user-attachments/assets/ea2c86cb-583c-4b9e-804a-fb7e37ddff32" />

Complete the following tasks to create a device profile.
1. Create a device profile.
2. Configure device attributes. Device attributes have the intrinsic properties and characteristics of devices associated with the profile. Configuring the device attributes involves defining parameters, for instance, device ID, location, firmware version, and other details that provide an overview of the identity and context of the device.
3. Configure downsampling intervals. You apply downsampling on edge nodes to reduce the data transmitted to the system. With this option, you configure devices to collect data more or less frequently than the profile's default. Some devices override this configuration based on protocols (for example, REST API) instead of relying on the system's collection intervals. By adjusting these settings, you balance capturing detailed data (higher sampling frequency, shorter collection interval) and reducing resource consumption (lower sampling frequency, longer collection interval). When configuring this option, the system applies to all metrics in the profile unless it is overridden.  
4. Add device metrics. Metrics represent the measurable data points that the device generates. You customize the data collection process by editing metrics to capture key performance indicators, operational parameters, and relevant measurements contributing to informed decision-making. With accurate metric configuration, the device profile captures the essential data points for analysis and visualization.
5. Add commands. Commands are actions or instructions that hEdge IoT Platform sends to devices to trigger specific operations or functions on those devices. Unlike the Read/Write feature for metrics, the Command feature focuses on instructing devices to perform specific actions. While Read/Write metrics deal with data retrieval and configuration, commands control device management. In summary, commands in hEdge IoT Platform send instructions and actions to devices, whereas reading and writing metrics are primarily about data collection and configuration.
Use commands for the following actions:
   * Turning on or off a device
   * Changing settings
   * Initiating a firmware update or performing any action that requires interaction with the device.
Example: Here is an example of a Windmill of how fields in a command are configured for a command name updateMetrics, with read/write status set to read, and parameters are WristAngle, WristRotation, and Base Rotation. In this scenario, the updateMetrics command is configured as a read command, indicating that its purpose is to collect data from the sensors of the Windmill. hEdge IoT Platform collects data for three specific parameters: WristAngle, WristRotation, and BaseRotation. These parameters are essential for monitoring the current state and position of the Windmill. When you run this command, hEdge IoT Platform triggers the Windmill to provide the current values for these parameters. You monitor and analyze the orientation and position of the Windmill in real-time.
6. View contextual attributes.

The following sections provide more details on these tasks.

### Before you begin
1. Get familiar with device attributes, metrics, and commands.
2. Make sure you have the right roles assigned to manage profiles. 

### To create a device profile
1. On the main dashboard of hEdge IoT Platform, select **Device management > Profile**.
2. On the Device profiles page, click **New profile**.
3. In the New device profile panel, to add additional details to this profile, enter the following information:
   * **Profile name**: Use this field to enter a device profile name. Make sure that the profile name is unique and descriptive to distinguish the device profile from others. Use underscore (_), not space, as a separator. For example, if you have a device profile related to manufacturing robots, name the device profile MFG-Robot, Robot_Profile, or RobotProfile. For example, type MFG_Robot.
   * (_Optional_) **Manufacturer**: Use this field to provide the manufacturer's name associated with the device type. While this field is optional, it can provide valuable information about the device's source. For example, if ABC Electronics manufactures this device, type ABC Electronics.
   * **Metric name**: Use this field to define specific data or measurements the associated devices provide. The metric name must describe the type of information hEdge IoT Platform collects. For example, if the device measures humidity, type the metric name as humidityLevel. Use underscore (_), not space, as a separator between words. For example, enter Device_ID. Use underscore (_), not space, as a separator between the Device and the ID. 
   * **Units of measurement**: Use this field to specify the unit in which the hEdge IoT Platform reports the metric data. It ensures that the data hEdge IoT Platform collects is presented in a standardized format, making it easier for users and systems to interpret. For example, enter units of measurement as degrees Celsius (°C), meters (m), liters (L), or percentage (%).
   * Field type: Select the appropriate field type from the list corresponding to the metric. The list type indicates the type of metric to be collected.
   * Read/Write: Select if the metric is read-only or write-only, or both. The following are the available options:
     * Read: Users can observe or report the metric data if they select this option. The Read/Write option indicates whether hEdge IoT Platform can read the metric value from the IoT device, the hardware, written back, or both.
     * Write: Users can modify or update the metric data through the device profile if they select this option. Users can change the data associated with this field.
     * Read/Write: Users can modify or update the metric data and also observe the metric data through the device profile if they select this option.  
4. Click **Add**.
hEdge IoT Platform displays the new device profile on the Device profile page. hEdge IoT Platform creates a basic profile and automatically takes you to this profile to add more attributes. After you create the new device profile, adjust the attributes to represent the specific device type or category. This process ensures that the profile aligns with the unique characteristics and functionalities of the associated devices. To achieve this alignment, edit and configure the device attributes, metrics, commands, and contextual attribute elements in the newly created device profile.
5. (_Optional_) To edit the device profile, perform the following steps:
   1. Click a device profile.
   2. In the Edit device profile panel, modify the fields.
   3. Click **Save**.


### To configure device attributes
1. On the device profile page, click the newly created device profile.
2. On the Edit device profile page, select **Device attributes > New**. 
3. In the New device attribute panel, enter the following information:
   * **Attribute Name**: This field refers to the name assigned to a specific attribute or property associated with a device profile. Identify and categorize various characteristics or data points related to the device. Use underscores (_) or no space as separators between words. For example, if the device measures humidity, type the metric name as DeviceID.
   * (_Optional_) **Default value**: This field is optional to specify a predetermined or initial value for a particular attribute in a device profile. hEdge IoT Platform uses this value as a starting point or fallback when the system does not override the default value in the devices associated with this profile. For example, if the sensor occasionally loses connection or fails to provide real-time data, set a default value for the Temperature attribute. For instance, set the default value to 'N/A' (Not Available) or a specific temperature, such as 25°C. If the sensor fails to transmit data, hEdge IoT Platform uses this default value to maintain continuity in data reporting.
4. Click **Add**.
5. Repeat steps 3 and 4 to add more device attributes.
6. (_Optional_) To edit the device attributes, perform the following steps:
  1. Click a device attribute.
  2. In the Edit device attribute panel, modify the fields and save your changes.

### To configure aggregation and downsampling intervals
1. On the Device profile page, click a profile.
2. On the Edit device profile page, select **Metrics**.
3. On the **Metrics** tab, perform the following steps:
   1. In the **Sampling interval** field, enter the frequency to capture data points in seconds. The default value is 240 seconds.
   2. In the **Collection interval** field, enter the interval in seconds to retrieve the latest data point from the node. The default value is 20 seconds.
   3. In the **Aggregates** option, select one or all of the following options:
      * **Average**: Selecting this option provides a general understanding of the typical value during that period. If checked, the system calculates the average value of all the data points collected from the node during the collection interval, like the average signal strength percentage in the specified collection interval of 20 seconds. The system records the values as <_metric name_>_avg. For example, if the metric is in temperature, then the system records the mean temperature as temperature_avg.
      * **Min**: Selecting this option helps identify potential dips or drops in the metric. If checked, the system stores the minimum value observed for the metric within the collection interval, such as the lowest signal strength percentage in 20 seconds. The system records the values as <_metric name_>_min. For example, if the metric is in temperature, then the system records the minimum temperature as temperature_min.
      * **Max**: Selecting this option helps identify potential spikes or peaks in the metric. If checked, the system stores the minimum value observed for the metric within the collection interval, such as the lowest signal strength percentage recorded in 20 seconds. The system records the values as <_metric name_>_max. For example, if the metric is in temperature, then the system records the minimum temperature as temperature_max. 
The system enables all options by default. If you turn off these checkboxes, the system stores only the latest value collected at the defined collection interval. 

### To add device metrics
1. On the Device profile page, click a profile.
2. On the Edit device profile page, select **Metrics > New**.
3. In the New metric panel, enter information in the following fields:
   * **Metric name**: Use this field to define the specific data or measurement the associated devices provide. Specify the metric name related to the device profile. This metric serves as a critical attribute for the profile. The metric name must describe the type of information the device collects. Use underscores (_), not spaces, as separators. For example, if the device measures humidity, type the metric name as humidity_Level.
   * **Unit**: Use this field to specify the unit in which the hEdge IoT Platform reports the metric data. It ensures that the data the device collects is presented in a standardized format, making it easier for users and systems to interpret. For example, enter units of measurement in degrees Celsius (°C), meters (m), or liters (L), or percentage (%).
   * **Field type**: Select the appropriate field type from the list corresponding to the device metric. The list type indicates whether the device collects metric data for reading (displaying) or writing (updating).
   * **Read/Write**: Define whether the metric is read-only, write-only, or both. The following options are available:
     * **Read**: Users can observe or report the metric data if they select this option. Users cannot modify the metric data directly through the device profile.
     * **Write**: Users can modify or update the metric data through the device profile if they select this option. Users can change the data associated with this field.
     * Read/Write: Users can modify or update the metric data and also observe the metric data through the device profile if they select this option.  
4. Click **Add**.
5. Repeat steps 3 and 4 to add more device metrics.
6. On the top-right corner of the page, click **Save**.
7. (_Optional_) To edit the device metric, perform the following steps:
   1. Click a device metric.
   2. In the Edit device attribute panel, modify the fields and click **Save**.

### To add a command
1. On the Device profile page, click the newly created device profile.
2. On the Edit device profile page, select **Commands** and click **New**.
3. In the New Command panel, perform the following steps:
   1. In the **Command Name** field, enter a name in alphanumeric characters. For example, enter updateMetrics.
   2. From the **Read/Write** list, select read-only. For example, select Read.
   3. In the **Parameters** field, select one or more metric names from the available list.
   4. Click **Add**.
4. Repeat step 3 to add more commands.
5. Click **Save**. You can modify all metrics, commands, and attributes before clicking Save, or click Save even if you decide to skip the remaining changes.
6. (_Optional_) To edit the device command, perform the following steps:
   1. Click a command.
   2. In the Edit command panel, modify the fields and save your changes.  

### To view contextual attributes
1. Click a device profile on the device profile page.
2. On the Edit device profile page, select a Contextual attributes pane.
If integrated with third-party integration, hEdge IoT Platform displays the Business pane with all the predefined attributes (as the Read Only attribute).

### To edit a device profile
1. On the main dashboard of hEdge IoT Platform, select **Device management > Profile**.
2. On the Device profiles page, click a profile name.
3. In the View profile panel, click **Edit**. 
4. In the Edit device profile panel, update the following fields:
   * Manufacturer: Provide the manufacturer's name associated with the device type, if applicable. 
   * Description: Specify the metric name related to the device profile. This metric serves as a critical attribute for the profile. 
   * Model Number: Indicate the unit of measurement associated with the metric. This detail is essential for accurate data representation. 
   * Label: Select the appropriate field type from the list corresponding to the metric. Options include Binary, Boolean, Float, Integer, and Unit.
5. Click **Save**. 

### To delete a device profile
**Important**: Deleting a device profile, attribute, metric, or command might lead to unintended disruptions or loss of critical data within hEdge IoT Platform. Therefore, exercise caution and perform thorough assessments to prevent potential adverse effects on device management and operations.

1. Confirm that no devices are dependent on or referencing this profile.
2. Detach the device profile from all IoT devices.
3. Perform the following steps to delete a device profile: 
   1. On the Device profiles page, select a device profile, and click **Delete**.
   2. In the warning message panel, click **OK**.
4. Perform the following steps to delete a device attribute:
   1. On the Edit device profiles page, select an attribute and click **Delete**.
   2. In the warning message panel, click **OK**.
5. Perform the following steps to delete a device metric:
   1. On the Edit device profiles page, click the **Metrics** pane.
   2. Select an attribute and click **Delete**.
   3. In the warning message panel, click **OK**.

## Managing IoT devices
Managing IoT devices is a fundamental aspect of hEdge IoT Platform. Integrating your devices into hEdge IoT Platform involves various tasks and operations. This section outlines the key actions related to IoT device management. After you create a device profile, the next step is associating the IoT devices to the profile. In this section, you learn how to register a device and assign the device profile to the device.
 
**Workflow for registering an IoT device and observing data**
<img width="1130" height="672" alt="image" src="https://github.com/user-attachments/assets/cab411ad-e75c-438f-adc9-b0f0e3b7825d" />

Perform the following steps to manage IoT devices:
1. Register an IoT device.
2. Adjust the device attributes.
3. Add data collection events.
4. Associate child devices.

### To register an IoT device
1. Open a web browser and enter the URL or IP address of hEdge IoT Platform.
2. On the hEdge IoT Platform user interface, log in with your user credentials.
3. In the hEdge IoT Platform user interface, select **Device management > Devices**.
4. In the Devices panel, click **New device**.
5. In the New device panel, enter the following information:
   * **Name**: Enter a custom name or a descriptive name to identify the device. Make sure the device name is alphanumeric characters and underscores (_). This field represents the user-defined name or label for the IoT device. This name also helps users identify and refer to the device in the system.
   * (_Optional_) **Description**: Use this optional field to add more information about the IoT device. The description might include device specifications, usage notes, or any other relevant information that helps understand the purpose or function of a device.
Node: Select a node responsible for collecting the data from the list. Use this option to assign the device to a particular node. This field refers to a specific edge node or device gateway with which the IoT device is associated. In many IoT systems, especially those by using edge computing, multiple nodes might exist, each responsible for managing a set of devices. When you select a node from the list, the system displays the host ID of the node next to the node ID.
Contact your system administrator if you do not find a node in the list.
   * **Device service**: Select the device service from the list. You must assign the correct device service to make sure integration and data exchange. The field specifies the device service or communication protocol the IoT device uses to interact with hEdge IoT Platform. Device services handle the communication, data collection, and control functions for specific types of devices. After you add a new device service to your environment, the new device service displays in the list.
   * **Profile**: Select a device profile from the list to assign to the device. This field associates the IoT device with a predefined device profile or template you created in Managing device profiles. The device profile defines a specific device type or model's capabilities, configurations, and behavior. Make sure that you manage the devices with similar characteristics consistently.
6. Click **Add**.

### To adjust the device attributes
**Important**: Device attributes are characteristics or properties associated with IoT devices. When you add a device attribute to a profile, you define a specific trait or detail that devices with that profile must possess or record. For instance, if you add a device attribute named Temperature, you specify that devices associated with this profile must record the temperature data. This attribute is a standard feature across all devices sharing the same profile. When you associate these attributes with the device profile, the attributes are available for configuration when adding or editing individual devices. Users can enter values for these attributes, customizing each device's settings according to the defined attributes in the profile.

1. In the **Device attributes** tab, click **Edit** next to **Location** to select an attribute.
2. In the Device Location panel, enter the location to map the device location. For example, enter Factory Assembly Line.
3. Complete other information, such as City, State, Country, Pin code, Latitude, and Longitude in the attribute panel.
4. Click **Save**.
5. In the attribute field you created while creating a device profile, perform one of the following steps:
   * Enter an appropriate value in the field. For example, enter a device serial number or software version.
   * Click **Set default** to use the default value you used in the device profile.

You need not perform any steps in the Contextual Attributes tab. hEdge IoT Platform integrations automatically handle these attributes.

### To add data collection events
1. On the Edit Device page, click the **Data collections** tab. In the Data collections tab, you manage the data metrics associated with this device.
2. To edit the list of metrics, enter the following information:
   * **Metric**: Select a metric or data points to collect from the device. For example, list this metric if the device measures temperature, humidity, and pressure.
   * **Interval**: Specify a frequency at which the device must collect data. This field is the time interval between data readings. For example, enter 60 to set the interval to collect data every minute. The default value is 30 seconds.
   * **Units**: Indicate the interval to collect data. You can choose the interval in milliseconds, seconds, minutes, or hours. 
3. To add more data collection events, click **Add data collection event**.

### To associate child devices
1. On the Edit Device page, click **Associations**.
2. To associate a new child device with this parent device, click **New**.
3. In the Add child device association panel, enter the following information:
   * **Filtered devices by**: Specify to filter child devices. You can filter the child device either by Profiles or Labels. 
   * **Select a profile or Select tags**: Select a device profile or a label to which you have attached to the child device from the list. For example, if you have associated a child device with a profile, select the attached device profile from the list. 
   * **Selected child devices**: Click the checkboxes to select one or more child devices. Each checkbox represents a child device you intend to associate with the parent device. The selection of child devices depends on your specific use case and requirements. For example, you select multiple child devices because they share a common purpose or location and manage them collectively as part of the parent device ecosystem.
4. Click **Add**.

## Device services
A device service is a software module for interacting with and managing a specific type or group of devices in the IoT environment. Device services abstract the complexities of device communication, ensuring a standardized and seamless integration of diverse devices into the hEdge IoT Platform environment.

Managing device services is an essential aspect of EdgeX Foundry. It provides a centralized mechanism for handling interactions between devices and the environment. Device services also establish communication between microservices and the physical devices in the IoT ecosystem. These services make sure integration, data flow, and control over the connected devices. 

### Using open-source device services
Open-source device services are developed and provided as part of the open-source EdgeX environment. These services are freely available, modifiable, and distributable under an open-source license, allowing developers and organizations to leverage, customize, and contribute to them. Open-source device services enable interoperability and flexibility in the EdgeX ecosystem.
**To use a device service**
1. Select the appropriate open-source device service based on your device type to use these services.
2. Navigate to the user documentation for the available open-source device services.
3. Follow the instructions to integrate the selected open-source device service into your deployment.
This step involves configuring the service with device-specific details, such as communication protocols, data formats, and connection settings. 
4. Install the new device service.
This step ensures seamless communication between your devices and the environment.
5. Verify the integration by checking device readings, commands, and interactions through the hEdge IoT Platform user interface.
