# ProjectFlow-Analytics

Data-Driven Project &amp; Workflow Performance Analysis

ProjectFlow Analytics is a Python-based portfolio project focused on operational data analysis, performance measurement, and data-driven decision support.

The project explores two operational scenarios: engineering project management and MRI workflow management, using synthetic datasets.

Project Objectives

* Analyze project schedule and budget deviations.
* Evaluate operational performance through KPIs.
* Identify potential workflow bottlenecks.
* Compare resource and process performance.
* Translate analytical findings into operational recommendations.

Project Modules

1. Engineering Project Management

Analyzes 10 synthetic engineering projects using:

* Planned vs. actual project duration
* Budget variance
* Project progress gaps
* Project status classification
* Identification of projects requiring attention

Key findings:

* 10 projects analyzed
* 6 projects classified as needing attention
* 2 projects classified as on track
* Average project delay: 10 days
* Average budget variance: 6.95%

2. MRI Workflow Management

Analyzes 12 synthetic MRI examination sessions using:

* Planned vs. actual examination duration
* Waiting time analysis
* Scanner performance comparison
* Workflow bottleneck identification
* Operational recommendations

Key findings:

* 12 MRI sessions analyzed
* Average waiting time: 15.75 minutes
* Maximum waiting time: 30 minutes
* MRI_B showed the highest average waiting time in this dataset.

Tools & Technologies

* Python
* Pandas
* NumPy
* Matplotlib
* Google Colab
* GitHub

Methodology

1. Synthetic data preparation
2. Data quality validation
3. KPI calculation
4. Exploratory data analysis
5. Data visualization
6. Operational insight generation


## Visual Results

### Engineering Project Status Distribution

![Engineering Project Status](visualization/engineering_project_status.png)

### MRI Scanner Performance Comparison

![MRI Scanner Performance](visualization/mri_scanner_performance.png)


Limitations

All datasets are synthetic and intended exclusively for educational and portfolio purposes.

The MRI analysis focuses on operational workflow metrics and does not involve real patient data, clinical outcomes, or medical recommendations.

The findings are illustrative and should not be interpreted as evidence of actual operational performance.

Project Purpose

This project demonstrates practical Python-based data analysis, KPI development, operational performance evaluation, and analytical decision support in engineering and healthcare technology contexts.
