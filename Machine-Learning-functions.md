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

