hEdge IoT Platform leverages Machine Learning (ML) for early detection of issues. You can use this feature to reduce downtime, increase operational efficiency, perform predictive maintenance, and improve remediation. The ML algorithms analyze device metrics, attributes, and contextual data to identify patterns and unusual behavior. By spotting trends and anomalies, ML helps prevent outages and service interruptions and quickly identifies root causes of issues to reduce resolution time. It optimizes resource management by predicting. ML also enhances security by detecting suspicious activities and effectively responding to threats.

The following diagram displays the data flow in the hEdge IoT Platform data stream system:
<img width="1044" height="562" alt="image" src="https://github.com/user-attachments/assets/8d2ede76-71fa-456c-b4e8-4fc4ac2e5fdc" />

The following list describes the components and their functions in the hEdge IoT Platform data stream:
* Device service: This service generates a raw metric stream based on data collected from various devices. The raw metrics include multiple data types, such as temperature and RPM.
* Enrichment pipeline: This pipeline enriches the raw metric data with additional device metadata and configuration details. The enriched data is stored in a time-series metric data store.
* Pipeline clients: The pipeline clients apply rules and machine learning predictions to the enriched metric data. The data flows through the rule execution and ML prediction stages to generate the hEdge IoT Platform event stream.
* Event generator: The event generators generate events based on the comparison of the ML prediction with user user-configured threshold.
* Command executors: The command executors take actions according to the data processed. For example, if the processed data contains issues, the executors create tickets for the identified issues.
* Dashboards: The Dashboards represent data visually for analysis and monitoring.

Redis and other external systems cache and fetch additional data required in the pipeline, ensuring a comprehensive and informed data processing and action execution mechanism.

## Supported algorithm types
The following list describes the support algorithm types with their purposes:
* Anomaly Detection: Identifies unusual patterns or situations that deviate from expected behavior based on historical data.
This algorithm generates a score representing the anomaly level, typically ranging from **Normal** to **Very Abnormal**.
* Classification: Supports single-class classification.
* Regression: Predicts the value of a target metric based on other input metrics.
* Time Series Prediction: Uses historical data to predict future values of a time-dependent metric.

## To create an ML model
1. In hEdge IoT Platform, navigate to Intelligence > Machine Learning, and click New Model.
2. In the New Model panel, perform the following steps:
   1. In the **Name** field, enter a descriptive name for the model.
   2. In the **Description** field, briefly describe the model's purpose and intended use.
   3. From the **Algorithm type** list, select one of the following algorithms:
      * **Classification**: Categorizes data into predefined groups or classes. For example, the classification algorithm type classifies devices based on their type or categorizes events based on their severity.
      * **Anomaly**: Detects unusual patterns or anomalies in the data, such as unexpected spikes in CPU usage, or unusual patterns in log files.
      * **Regression**: Forecasts future data points based on historical data, such as resource usage or performance metrics.
      * **Time series**: Identifies trends and patterns in time-dependent data, such as detecting seasonal variations in sensor readings, or analyzing trends in network traffic.
   4. In the Algorithm name list, the system automatically selects any of the algorithms based on the Algorithm type specified in step 3c.
The following are the algorithms supported:
      * **RandomForest-Classification**: Random Forest is an ensemble learning method that creates multiple decision trees during training. It then combines the predictions from these individual trees to make the final classification. This approach reduces overfitting and improves model accuracy.
      * **AutoEncoder-Anomaly**: AutoEncoders are neural networks designed to reconstruct their input data. An AutoEncoder-Anomaly model is trained to reconstruct standard data. When presented with anomalous data, the reconstruction error increases significantly. The system uses the difference in the reconstruction error to detect anomalies.
      * **LightGBM-Regression**: Light Gradient Boosting Machine (LightGBM)-Regression is a robust, gradient-boosting framework known for its speed and efficiency. In the context of regression, LightGBM builds an ensemble of decision trees to predict a continuous target variable. The algorithm does this by sequentially adding trees. trees. Each new tree corrects the errors of the previous one
      * **Multivariate-Deep-TimeSeries**: This algorithm constitutes Multivariate and Deep time series. The multivariate considers multiple input variables that change over time and deep employs a deep learning architecture, such as Recurrent Neural Networks (RNNs) or Long Short-Term Memory (LSTM) networks, which are well-suited for analyzing sequential data.
   5. Click Create.
The system displays the newly created ML Model page with the Data configuration tab.

## To configure an ML model
1. Define the model data by performing the following steps:
   1. In the **Data configuration** tab, go to the **Input Data** section and click **Select**. The system displays the Primary Profile panel.
   2. From the Primary Profile list, click Select and select the profile that contains the data you want to use for your model. If the profile is not listed, create a new one.
   3. In the Select model fields dialog box, perform the following steps to select the device attributes and metrics:
      1. Click **>** next to **Device Attributes** to expand the list, see the specific fields, and select device attributes.
      2. Expand the **Metrics **list and select metrics.
      3. (_Optional_) Use the **Add selections** from other device profiles pane to combine the data from other profiles with this data.
The system displays profiles only if matching profiles are available.
**Note**: This option becomes available exclusively when profiles share common attributes. For instance, if both a wind turbine and an HVAC profile include location as a shared attribute, they appear as selectable candidates for metric extraction. To generate training or prediction-ready data, the system merges devices from the Wind Turbine and HVAC datasets that share identical location values. This operation ensures a cohesive feature set aligned with machine learning requirements.
      4. Click OK. You can see the configuration added on the Data Configurations tab.
   4. If you selected **Classification** as the algorithm type, perform the following steps :
      1. Click **Select**.
      2. In the **Output feature name** field, provide the column name the classifier will use for training and classification.
      3. Click Save
   5. If you selected **Time Series** as the algorithm type, perform the following steps:
      1. In the **Min. no of past sequences to consider for the prediction** field, specify the minimum number of past sequences for prediction.
      2. In the **No. future sequences to predict** field, enter the number of future sequences to predict based on the previous sequences.
   6. If you selected **Regression** as the algorithm type, perform the following steps:
      1. From the **Primary Profile** list, click **Select **and select the profile containing the data you want to use for your model. The system displays the option to select model fields.
      2. To select the device attributes and metrics, perform the following steps:
         1. Click **>** next to **Device Attributes** to expand the list, see the specific fields, and select device attributes.
These are static properties of a device, such as a host, device name, device model number, etc.
         2. Click **>** next to **Metrics** to expand the list and select the metrics.
These are dynamic measurements or readings from the device, such as speed, power output, temperature, etc.
         3. (_Optional_) Use the **Add selections from other device profiles** pane to combine the data from other profiles with this data.
The system displays profiles only if matching profiles are available.
2. Define the collection interval and add filters by performing the following steps: 
   1. In the Data collection interval pane, perform the following steps:
      1. In the **Time period** field, specify the duration for training data. The default value is 0.25 seconds every day.
      2. In the **Sample every** field, define how frequently you want to sample the data points within the specified time.
The appropriate sampling rate depends on the frequency of changes in your data. The default value is 10 seconds. 
      3. Make sure that the Use same interval for prediction option is selected to make predictions after the system trains the model using the same time and sample rate.
   2. In the Data filter pane, perform the following steps based on specific criteria:
      1. From the **Attribute** list, select the attribute to filter.
      2. From the Operator list, select the comparison operator such as **Equals**, **Contains**, or **Excludes**. When managing filters, note the rules regarding operator options. To use an Equals filter for a specific attribute, do not employ Contains or Excludes for that attribute in another filter. To opt for Contains as the operator, use only Excludes for the attribute in another filter, and the converse is true.
   3. (_For the Anomaly algorithm type only_) Click the Health score reporting option to create a simplified view of health scores.
   4. Click Save. The system checks if enough data is available based on the selected criteria. If sufficient data is available, you can see a message on the Data configuration tab
   5. Click Preview data to preview the data used for training and validate that the data is correct and complete.
   6. (_Optional_) Click Download-ready to download the trained data.
**Note**: To enable the button, you must first click Download data to begin data collection. Once the collection is complete, Download Ready appears in green, indicating the download is available.  This process is required the first time and after any configuration changes.
   7. (_Optional_) Click Revert changes to undo any changes made on this screen.

## Training a new ML model
ML models are trained on data to identify patterns and relationships. These learned patterns enable the models to make predictions or decisions on new, unseen data. Once trained, ML models can automate tasks and optimize operations. Use the Train & deploy tab to begin the training process and subsequently deploy your model.

### Before you begin
* Make sure you have a zip file containing a script.
* If you have a trained model externally, you must package the saved model files, such as weights, architecture, and so on, into a ZIP file containing a script that performs the training with any necessary data files, configuration files, or dependencies. The ZIP file must not exceed 20.00 MB.

### To train a new ML model
1. In the ML Model, click the Train & deploy tab.
2. In the Train & deploy tab, click Train new version and perform the following steps:
   1. In the Training name field, enter a descriptive name for this training run or model version.
This name helps you identify this specific training instance in the future. Use a name that reflects the specific data for training.
   2. Click Attach a file to open a file browser and then select the ZIP file from your local system.
A zip file must contain a script that performs the training with any necessary data files, configuration files, or dependencies. If you have a trained model externally, you can package the saved model files, such as weights, architecture, and so on, into a ZIP file containing a script that performs the training with any necessary data files, configuration files, or dependencies. The ZIP file must not exceed 100.00 MB.
   3. Click Train.
The system uploads the ZIP file and initiates the training process or deployment of the pre-trained model.
You can see the model in the list on the Train & deploy tab.
   4. Monitor the training progress in the Training status column.
The following list describes the training statuses: 
   * **New**: The ML model is newly created but has not yet undergone training. The model is in its initial state and has not started learning from the provided data.
   * **TrainingInProgress**: The ML model is now undergoing training. The model is actively learning patterns and relationships from the provided training data.
   * **TrainingCompleted**: The ML model's training process is complete. The model has finished learning from the training data and is ready for use in making predictions or analyses.
   * **TrainingFailed**: The ML model's training process failed. The model needs to be investigated for errors and corrected accordingly. 
   5. Wait for the Training status to show Completed before deploying the model.

## To deploy ML models
1. Click Manage deployments.
The system displays one of the following statuses:
   * **Last status**: Shows the model's current deployment status on that specific node. Examples include ModelDeployed and ReadyToDeploy.
   * **Node host**: Shows the hostname or identifier of the node.
   * **Last version**: Indicates the previous version of the model that was deployed to that node.
2. In the Deploy tab, select one or more nodes to deploy with ReadytoDeploy status.
3. Click Deploy.
The system initiates the deployment process to the selected nodes.
4. Observe the last status column in the table to see the updates that reflect the deployment progress.
The system displays statuses such as Deploying while the deployment is in progress. After the deployment is complete, the system displays the ModelDeployed status.
5. Return to the Train & deploy tab to monitor the overall deployment status in the Deployment status column of the version table.

## (_Optional_) Configuring the event setup
With this option, you to define rules that trigger events (alerts) based on the model's predictions (anomaly scores). 

### Before you begin
* Make sure that you configure the Machine Learning model in hEdge IoT Platform. 
* Make sure that you completed the training process for the specific machine learning model.

### To configure the event setup for Anomaly, Time Series, and Regression
1. On the Train & deploy tab, click Event Setup.
2. In the Event name field, enter a descriptive name for the event.
3. In the Description field, briefly describe what this event signifies.
4. In the Severity & Conditions pane, perform the following steps to define the severity and conditions that trigger events at different severity levels:
   1. Select the severity level by checking Minor, Major, or Critical options to enable each severity.
The Prediction field indicates that the condition is based on the model's prediction for each enabled severity level.
   2. From the Select list, select an operator, such as Between, Greater than, and Less than.
   3. In the From field, enter the numerical value(s) for the comparison.
   4. In the Stabilization period, input a value in the Repeating Occurrences field to specify how often the system must meet the condition consecutively before triggering an event.
For example, if you set the value to 1, hEdge IoT Platform triggers an event immediately when it meets the condition. If you set the value to 3, the condition must be valid for three consecutive data points before hEdge IoT Platform triggers an event. By doing so, you can avoid spurious alerts due to momentary fluctuations.
5. Click Save.

### To configure the event setup for Anamoly, Time Series, and Regression
1. On the Train & deploy tab, click Event Setup.
2. In the Event name field, enter a descriptive name for the event.
3. In the Description field, briefly describe what this event signifies.
4. In the Severity pane, perform the following steps to define the severity that trigger events at different severity levels:
   1. Select the severity level, selecting Minor, Major, or Critical options to enable each severity.
The Prediction field indicates that the condition is based on the model's prediction for each enabled severity level.
   2. In the Condition pane, to specify the criteria that must be met for the event to be triggered, perform the following steps:
      1. In the Status field, enter a status and then select an operator, such as Greater than, Equal to, or Less than.
The status field represents the classification result from the ML model. It indicates the predicted state based on input features, for example Normal, Anomalous, Warning, or Failed.
      2. In the Confidence field, enter a numerical value(s) for the comparison and select an operator, such as Greater than, Equal to, or Less than.
   3. A numerical value, for instance 0.6, represents the model's confidence in its prediction. A higher value indicates greater certainty in the classification.In the Stabilization period, input a value in the Repeating Occurrences field to specify how often the system must meet the condition consecutively before triggering an event.
5. Click Save.

## To delete an ML model
1. Make sure that that trained model is not attached to any device profiles.
2. In hEdge IoT Platform, navigate to Intelligence and click Machine Learning.
3. Select one or more model checkboxes and click Delete.
The system displays a prompt to confirm the deletion action.
4. Click Delete.
The system removes the deleted ML model from the list. 

## To duplicate an ML model
1. In hEdge IoT Platform, navigate to Intelligence and click Machine Learning.
2. Select a model to duplicate from the list and then click Duplicate model.
3. In the cloned model panel, perform the following steps:
   1. In the Name field, rename the model's name.
   2. By default, the system appends Copy to the end of the existing model name.
   3. (Optional) In the Description field, briefly describe the model's purpose and intended use.
   4. Click Duplicate.
The system displays the newly created ML model in the list. 

## To undeploy an ML model
1. In the Intelligence > Machine Learning page, click the model name to detach the trained data from the node.
2. Click the Train & Deploy tab.
3. Click Manage deployments.
4. In the Manage deployments side panel, click the Undeploy tab.  
5. Select one or more nodes with the ModelDeployed status.
6.  Click Undeploy.
The system begins the model-detaching process from the selected nodes. Once the process is complete, the selected nodes move back to the Deploy tab.
Return to the Train & deploy tab to monitor the overall deployment status in the Deployment status column of the version table.

## To delete algorithms
1. Make sure that you have not attached the algorithm to any configurations. 
2. On the hEdge IoT Platform page, navigate to Intelligence and click Machine Learning.
3. Click Manage Algorithm.
The table displays the list of algorithms with corresponding columns.
4. Select one or more non-prebuilt algorithms to delete from the list and click Delete.
The system displays a prompt to confirm the delete action.
5. Click Delete.

## Duplicating an algorithm
BMC ships with pre-built algorithms for basic common tasks. However, these may not be ideal for all data or specific needs. If you want slightly different versions of the same algorithm type for different datasets or specific use cases, you can clone the algorithm and modify the algorithm, to suit your requirements without starting from scratch each time.

### To duplicate an algorithm
1. On the hEdge IoT Platform page, navigate to Intelligence and click Machine Learning.
2. Click Manage Algorithm.
The table displays the list of algorithms with corresponding columns.
3. Select an algorithm to duplicate from the list and then click Duplicate algorithm.
4. In the Duplicate algorithm popup, do the following:
   1. In the Name field, rename the algorithm for easy
By default, the system appends Copy to the end of the existing algorithm name.
   2. In the Description field, briefly describe the algorithm's purpose and intended use.
   3. Click Duplicate.

## Handling overwritten Docker images
The system continuously monitors the approved training and prediction images associated with custom models. If any of these images are overwritten without approval, the notification alerts you that the Docker image has been updated without authorization. The subsequent training and deployment processes will fail due to the unauthorized image change.

### To manage overwritten images
1. On the hEdge IoT Platform page, navigate to Intelligence and click Machine Learning.
2. Click Manage Algorithm.
The table displays the list of algorithm types with corresponding columns.
3. Under the Status column heading, roll the mouse over the image-2025-1-29_15-23-49.png icon.
4. Click the custom algorithm type (BYOA) to edit.
5. Review the changes made to the overwritten image file, and perform one of the following tasks:
   * If the changes are valid and acceptable, perform the following tasks:
     1. Click Approve New Image & Save.
The system displays the confirmation message.
     2. Click Save.
This system approves the updated Docker image and uses the updated image for training and deployment
   * If you do not approve of the changes, revert the image in the registry to this version. The system requires the previously approved and valid Docker image. 

### Deleting an algorithm
You can delete the custom and cloned algorithms from the hEdge IoT Platform environment. Use caution before deleting the algorithm as you cannot restore it once deleted from the system.  
You can not pre-built algorithms from the system.

### To delete an algorithm
1. Make sure that you can not pre-built algorithms from the system.
2. On the hEdge IoT Platform page, navigate to **Intelligence **and click **Machine Learning**.
3. Click **Manage Algorithm**.
The table displays the list of algorithms with corresponding columns.
4. Select one or more non-prebuilt algorithms to delete from the list and click **Delete**.
The system displays a prompt to confirm the delete action.
5. Click **Delete**.



