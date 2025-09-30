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
2. Configure the device attributes.
3. Configure downsampling interval.
4. Add the device metric.
5. Add commands.
6. View contextual attributes.

The following sections provide more details on these tasks.

### Before you begin
1. Get familiar with device attributes, metrics, and commands.
2. Make sure you have the right roles assigned to manage profiles. 

### To create a device profile:
1. On the main dashboard of hEdge IoT Platform, select **Device management > Profile**.
2. On the Device profiles page, click **New profile**.
3. In the New device profile panel, to add additional details to this profile, enter the following information:
   * Profile name: Use this field to enter a device profile name. Make sure that the profile name is unique and descriptive to distinguish the device profile from others. Use underscore (_), not space, as a separator. For example, if you have a device profile related to manufacturing robots, name the device profile MFG-Robot, Robot_Profile, or RobotProfile. For example, type MFG_Robot.
   * (_Optional_) Manufacturer: Use this field to provide the manufacturer's name associated with the device type. While this field is optional, it can provide valuable information about the device's source. For example, if ABC Electronics manufactures this device, type ABC Electronics.
   * Metric name: Use this field to define specific data or measurements the associated devices provide. The metric name must describe the type of information hEdge IoT Platform collects. For example, if the device measures humidity, type the metric name as humidityLevel. Use underscore (_), not space, as a separator between words. For example, enter Device_ID. Use underscore (_), not space, as a separator between the Device and the ID. 
   * Units of measurement: Use this field to specify the unit in which the hEdge IoT Platform reports the metric data. It ensures that the data hEdge IoT Platform collects is presented in a standardized format, making it easier for users and systems to interpret. For example, enter units of measurement as degrees Celsius (°C), meters (m), liters (L), or percentage (%).
   * Field type: Select the appropriate field type from the list corresponding to the metric. The list type indicates the type of metric to be collected.
The following table describes the field types, their descriptions, and examples for reference:
<img width="1232" height="851" alt="image" src="https://github.com/user-attachments/assets/04f7ef40-8949-426c-a63b-3eb6d4e7512e" /> 
   * Read/Write: Select if the metric is read-only or write-only, or both. The following are the available options:
     -Read: Users can observe or report the metric data if they select this option. The Read/Write option indicates whether hEdge IoT Platform can read the metric value from the IoT device, the hardware, written back, or both.
     -Write: Users can modify or update the metric data through the device profile if they select this option. Users can change the data associated with this field.
     -Read/Write: Users can modify or update the metric data and also observe the metric data through the device profile if they select this option.  
4. Click Add.
hEdge IoT Platform displays the new device profile on the Device profile page. hEdge IoT Platform creates a basic profile and automatically takes you to this profile to add more attributes. After you create the new device profile, adjust the attributes to represent the specific device type or category. This process ensures that the profile aligns with the unique characteristics and functionalities of the associated devices. To achieve this alignment, edit and configure the device attributes, metrics, commands, and contextual attribute elements in the newly created device profile.
5. (_Optional_) To edit the device profile, perform the following steps:
   a. Click a device profile.
   b. In the Edit device profile panel, modify the fields.
   c. Click **Save**.


### To create a device profile:
1. 
