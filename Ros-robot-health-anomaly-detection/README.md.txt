# Robot Mission Anomaly Detection

## Project Overview

This project analyses robot mission execution and operational log data to identify unusual behaviour and potential anomalies.

The project combines data analysis, feature engineering, machine learning, and data visualisation. Python and Pandas were used to explore and prepare the data, while an Isolation Forest machine learning model was used to detect anomalous robot mission executions. The final results were visualised in an interactive Power BI dashboard.

## Project Objectives

The main objectives of this project were to:

- Explore robot mission execution and log data.
- Identify patterns in mission performance and operational events.
- Engineer useful features from robot execution logs.
- Detect unusual mission executions using machine learning.
- Investigate the characteristics of detected anomalies.
- Present the results in a clear Power BI dashboard.

## Tools and Technologies

- Python
- Pandas
- Scikit-learn
- Jupyter Notebook
- Isolation Forest
- Power BI
- DAX

## Data Analysis and Feature Engineering

The dataset contains robot mission execution information and operational log events.

During the analysis, several features were used or created to help identify unusual execution behaviour, including:

- Mission duration
- Log count
- Error log count
- Warning log count
- Navigation failure count
- Disconnect count
- Task failure log count
- Mission failure log count
- Task start count
- Task completion count
- Task start-to-completion gap

Log events were analysed and grouped by execution ID to create execution-level features for machine learning.

## Machine Learning Approach

An Isolation Forest model was used for anomaly detection.

Isolation Forest is an unsupervised machine learning algorithm designed to identify observations that behave differently from the majority of the data.

The model assigned each robot mission execution:

- `1` = Normal execution
- `-1` = Anomalous execution

An anomaly score was also generated to help compare how unusual each detected execution was.

## Results

The final dataset contained:

- **67 total executions**
- **60 normal executions**
- **7 anomalous executions**
- **10.45% anomaly rate**

One of the strongest detected anomalies showed:

- **72 task-start events**
- **2 task-completion events**
- **Task start-to-completion gap of 70**
- **77 log events**

This indicated highly unusual repeated task-start activity compared with other robot mission executions.

Other detected anomalies showed patterns including high error counts, navigation failures, unusual mission duration, and unusual combinations of operational activity.

## Power BI Dashboard

A Power BI dashboard was created to present the anomaly detection results.

The dashboard includes:

- Total executions
- Anomalous executions
- Normal executions
- Anomaly rate
- Anomalies by mission
- Anomaly score by execution
- Errors by anomalous execution
- Detailed anomaly investigation table

The dashboard allows detected anomalies to be reviewed alongside operational features such as duration, error count, navigation failures, task activity, and anomaly scores.

## Project Structure

```text
robot-mission-anomaly-detection/
│
├── data/
│   └── original data files
│
├── notebooks/
│   └── ros_topic_anomaly_detection.ipynb
│
├── outputs/
│   └── robot_anomaly_results.csv
│
├── dashboard/
│   ├── robot_mission_anomaly_detection.pbix
│   └── dashboard_screenshot.png
│
└── README.md

