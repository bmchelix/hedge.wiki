Rules are essential components for event generation and are particularly suited for handling enriched data streams. These rules serve as logical constructs that dictate specific actions or outcomes based on predefined conditions within a data stream. The generation of events is contingent upon the configuration of actions to initiate the event. Workflow activation through rules requires an explicit definition in Node-RED, a third-party entity. You can set up rules to monitor the device data, such as metrics, environmental conditions, or system performance.  

Rules serve the purpose of detecting or recognizing items of significance, such as high temperatures, in the real-time streaming data collected at the hEdge IoT Platform. After these significant items are identified, rules define the subsequent actions.

The streaming data in hEdge IoT Platform, on which rules are applied, encompasses contextual information about the device, including details such as car model, year of manufacture, and car driver's name. This additional information helps create robust and versatile rules.

## Creating a rule

With Rule Designer, you can perform the following tasks:
* Automate responses to specific events or conditions.
* Streamline the operations by defining rules that make the setup efficient and responsive. 
* Customize rules to your specific use cases to address unique challenges.

### User scenario for using Rule Designer
A customer creates a rule in Rule Designer to safeguard their machinery and maintain operational efficiency. This real-world scenario demonstrates the practical application of hEdge IoT Platform in monitoring and automating essential processes based on specific events, ensuring the uninterrupted performance of critical equipment.
<img width="1427" height="794" alt="image" src="https://github.com/user-attachments/assets/ab3ec560-873f-4c21-b4b4-b03171416ee6" />

### Before you begin
* Clearly understand the metrics and data points relevant to your use case. Identify the specific metrics to monitor or trigger actions.
* Determine the threshold values for the selected metrics. Thresholds define the conditions that trigger the rule.
* Familiarize yourself with the events that can be generated based on the rule conditions. Events are outcomes triggered when the rule criteria are met.
* Consider the broader context of your IoT deployment and how the rule aligns with overall operational goals and objectives.

### To create a rule
1. On the hEdge IoT Platform page, select Rules and workflows > Rule Editor.
2. In the left pane of the Rule Designer page, select a node to design a rule.
3. In the Configure Nodes pane, click the Rules tab. 
4. In the Rules tab, click New.
5. In the Rule ID field, provide a meaningful and descriptive name for your rule.
This name must reflect the purpose of the rule.
6. From the Profile list, select a device profile. 
7. In the Definition tab, under SQL pane:
   1. Specify the conditions that trigger the rule.
These conditions are based on various device metrics or events.
   2. Select the appropriate metric, event, or data source on which hEdge IoT Platform must apply the rule.
   3. Set the condition parameters, such as threshold values or specific event triggers.
Use logical operators to define complex conditions if necessary.
8. In the Actions tab, perform the following steps:
   1. To create a new event, perform the following steps:
     1. Select New action > Event.
     2. In the Event panel, complete the following mandatory fields.
These actions include sending notifications, generating events, or triggering workflows:
         * **Name**: This field specifies a user-friendly name for the mapped data point.
         * **Message**: This field defines a path name or reference to locate the event message's data. It leverages a dot notation syntax.
In dashboards or alerts, furnish a concise description of the detected issue. It is crucial to include the device name associated with the event generation. Use the GoTemplate notation for dynamic value population to insert the actual device name, such as {{.device}}. hEdge IoT Platform replaces the content in the brackets with the value you define in the rule.
          * **Device name**: This field specifies the name of the device that generated the event message. The system uses the default value from {{.device}} with the actual device name by using the GoTemplate notation.
          * **Severity**: This field assigns a severity level to the event message. The drop-down menu contains predefined options like High, Low, and Medium.
          * **Correlation ID**: This field assigns a unique identifier to the event message to aid tracking and correlation, such as rule and device instance. The message element reference using dot notation displays this field.
The correlation ID is crucial for correlating events and subsequent actions, such as closing events or creating tickets.
          * **Related metric**: This field includes the metric's name whose threshold is used in the rule.
          * **Actual value**: This field captures the specific value extracted from the event message. The message element reference using dot notation is displayed in this field. For example {{.oilLevel}}).
          * **(Optional) Threshold**: This field might define a threshold value for the data point extracted from the message. If the actual value exceeds the threshold, it might trigger an alert or notification.
          * **(Optional) Status**: This field shows the current status of the event message. The drop-down menu contains predefined options such as open and closed.
          * **(Optional) Unit**: This field specifies the unit of measurement for the data point extracted from the message.
          * **Additional Data**: This field provides additional information about the generated event (for example, Location). It supports name-value pairs with dynamic values.
We recommend leaving the current configuration in the Advanced Options tab as is.
       3. Click Save.
       4. hEdge IoT Platform generates a fresh event incorporating user-specified details such as a name and additional information. This event is subsequently accessible for viewing in the Dashboards. To automate responses to specific events, you must have the option to design a workflow activated on the reception of this particular event. For example, you can establish a dedicated workflow for creating a work order triggered by detecting a low oil level.
    2. To add a REST API, perform the following steps:
       1. Click New action > Call Rest API.
       2. In the Call Rest API panel, complete the following mandatory fields. These actions include sending notifications, generating events, or triggering workflows:
          * **Name**: Provide a unique identifier for the HTTP sink to distinguish it from others in the configuration.
          * **Request Method**: Select the HTTP method for the request, such as GET, POST, PUT, HEAD, or DELETE.
          * **URL**: Enter the Uniform Resource Locator (URL) that indicates the endpoint where the HTTP request will be directed.
          * **Omit Empty Results**: Set to true to make sure that if the SELECT result is empty, the output will not feed into the sink operator.
          * **Send Single Results**: Use to configure how the output messages are received. If set to false, the output message will be in the format {“result”:”${the string of the received message}”}.
          * **Data Template**: Use the Golang template (format string) to specify the output data format. The input for the template is the sink message, which is always an array of maps. The raw input will be considered the data if no data template is specified. For instance: 
The JSON body structure of a REST API refers to the format in which data is organized and represented when making requests or receiving responses to and from a RESTful web service. It adheres to the JSON (JavaScript Object Notation) format, a lightweight data interchange format.
The structure depends on the specific requirements of the REST API and the data it deals with.
          * **Headers**: Use additional headers for the HTTP request to provide extra information about the request or the client in the key value format.
**Important**: We recommend leaving the current configuration in the Advanced Options tab as is.
    3. To add a Log, perform the following steps:
       1. Select New action > Log.
       2. In the Log panel, complete the following mandatory fields to resolve:
 9. In the Options tab, perform the following steps:
       1. To use the event time as the time stamp for rule evaluation, click the Use Event Time as Timestamp toggle (noun) key.
       2. In the Late Tolerance (ms) field, specify the acceptable latency tolerance in milliseconds.
       3. In the Buffer Length field, set the buffer length for handling incoming events.
       4. In the Check Point Interval (ms) field, define the checkpoint interval in milliseconds.
       5. To add metadata in the actions that the rule triggers, click the Send Metadata to Actions toggle key.
       6. In the Concurrency field, configure the concurrency settings based on your requirements.
       7. In the QoS list, select the appropriate quality of service (QoS) level for rule execution.
10. To save and enable the rule:
       1. After configuring the rule conditions and actions, save the rule.
       2. Enable the rule to monitor your IoT ecosystem's specified metrics or events.
11. To test and monitor:
       1. Test the rule by generating sample data or events that match the defined conditions.
       2. Monitor the rule's performance and make sure that it responds as expected.

## Activating or deactivating rules
You can activate or deactivate rule options in Rule Designer to control the operational state of specific rules. These options provide flexibility in managing automated responses and adjustments based on changing requirements or system conditions.

You can deactivate rules when you want to:
* Temporarily suspend operations or make updates to configurations
* Prevent rules from actively processing data and triggering actions temporarily
* Carry out maintenance or troubleshoot an issue
You can activate the rule when you want to:
* Monitor, evaluate, and respond to incoming data streams or events
* Automate actions based on defined conditions
* Enable automation and real-time decision-making based on the defined logic in the rule

### Before you begin
* Make sure you understand the rules you intend to activate or deactivate. Know the specific rule names and their functions.
* Familiarize yourself with the activation status of each rule. Identify whether a rule is currently active or inactive.
* Understand the configurations and conditions set in each rule. This information is essential for making informed decisions when activating or deactivating rules.
**Important**: Be aware of the system's current state and the impact that activating or deactivating rules might have on ongoing processes.

### To activate or deactivate rules
1. On the hEdge IoT Platform page, select Rules and workflows > Rule Editor.
2. In the left pane of the Rule Designer page, select a node to design a rule.
3. In the Configure Nodes pane, click the Rules tab. 
4. In the Rules tab, perform one of the following steps:
   * To activate a rule:
      1. From the list of available rules, select an inactive rule to activate.
      2. Click Activate.
   * To deactivate a rule:
      1. From the list of available rules, select an active rule to deactivate.
      2. Click Deactivate.

## To edit a rule
1. On the hEdge IoT Platform page, deactivate the rule that you want to edit.
2. On the left pane of the Rule Designer page, select a node.
3. In the Configure Nodes pane, click the Rules tab. 
4. In the Rules tab, locate the node to edit and click the node. 
5. Modify the rule conditions, actions, or any other parameters as needed.
6. Click Save.

## To delete a rule
1. On the hEdge IoT Platform page, deactivate the rule that you want to delete.
2. On the hEdge IoT Platform page, select Rules and workflows > Rule Editor.
3. On the left pane of the Rule Designer page, select a node. 
4. In the Configure Nodes pane, click the Rules tab.  
5. In the Rules tab, select a node and click Delete. 
hEdge IoT Platform displays the confirmation panel.
6. Click Yes.

## Copying a rule
With this feature, you copy the refined rule for one node and apply the same rules to another node. By copying rules for another node, you improve the manageability and scalability of your rule configurations in hEdge IoT Platform, contributing to an efficient and streamlined operational workflow.
You also: 
* Apply consistent rule configurations across multiple nodes, reducing the need to re-create similar rules for different devices.
* Copy rules to streamline the process, especially when rules share common conditions or actions.
* Duplicate and customize rules based on specific node requirements.
* Apply an update or change to a rule universally by modifying the original rule, and the changes are automatically reflected in all copied instances.

### Before you begin
* Identify the rule that you intend to copy. Make sure that the rule is already created and configured for a specific node.
* Clearly understand the target node or device to apply the copied rule. 
* Verify that the rule you plan to copy is compatible with the target node and that the conditions and actions defined in the rule align with the new node's requirements.
* Understand the configuration details and specifications of the target node. 
* Confirm that you have the necessary permissions to copy rules and apply them to different nodes.
* Understand the purpose of copying the rule to another node. 

### To copy a rule to another mode:
1. On the hEdge IoT Platform page, select Rules and workflows > Rule Editor.
2. In the left pane of the Rule Designer page, select a node to design a rule.
3. In the Configure Nodes pane, click the Rules tab. 
hEdge IoT Platform displays the list of rules panel:
<img width="1810" height="864" alt="image" src="https://github.com/user-attachments/assets/cd4a9c08-a065-49c3-8164-4fe4025b352b" />
4. In the Rules tab, perform the following steps:
   1. From the list, click the rule to copy.
   2. Click Copy to initiate the copy process.
hEdge IoT Platform displays the Copy rule panel with a specific target node or device to apply the copied rule.
<img width="640" height="610" alt="image" src="https://github.com/user-attachments/assets/e8522278-5873-4b83-a861-f61bdb59b5c7" />
   3. In the Target pane, select the appropriate node from the available options.
   4. Click Copy.

## Viewing a data stream
hEdge IoT Platform ships a predefined data stream called enrichedStream. This stream acquires contextual data from connected devices, sensors, and external systems and helps configure the rules. 

The data source signifies where the data originates, and the stream type specifies its classification, such as EdgeX. The configuration keys are used for enrichment data, providing additional information to enhance the data. Stream formats in JSON define the structure in which the data is presented. They represent real-time or historical data. You can use this data in Rule Designer to create rules based on specific conditions or events.

### Before you begin
Make sure that devices, sensors, or systems generating data streams are connected and integrated with hEdge IoT Platform.
Confirm that active data streams are available in the hEdge IoT Platform environment. Data streams are sourced from devices or external systems.
Verify that the configuration for data sources is correctly set up. Configuration details might include authentication, endpoint settings, and other parameters depending on the data source.

### To view a data stream
1. On the hEdge IoT Platform page, select Rules and workflows > Rule Editor.
2. On the left pane of the Rule Designer page, select a node to view a stream.
3. In the Configure Nodes pane, click the Streams tab.
4. In the Streams tab, click a stream.
hEdge IoT Platform displays the following panel:
<img width="644" height="885" alt="image" src="https://github.com/user-attachments/assets/57af95c4-87b0-4e79-a3f9-529d4f47b6cd" />
5. In the View Stream panel, observe the following fields:
Name: Indicates the identifier for the data stream.
Datasource: Specifies the origin or provider of the data. In this case, the data source is enrichedStream.
Stream type: Specifies the type of stream, such as EdgeX.
Configuration key: Refers to the configuration key associated with enrichment data.
Stream format: Indicates the format of the stream in JSON.
 


