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

## To define the collection interval and add filters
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



