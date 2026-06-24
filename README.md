💧 Water Potability Audit: Analyzing Safety & Quality Indicators

Overview

This project conducts a comprehensive analysis of 2,011 water samples to understand the chemical and physical characteristics that determine water potability. The analysis identifies key safety indicators and contamination patterns to support water quality management and regulatory compliance.

Problem Statement

Water utility organizations face three critical challenges:


Inconsistent Quality Monitoring: Lack of systematic analysis to identify which chemical factors most strongly indicate potability
Contamination Detection: Difficulty detecting non-potable sources before distribution
Resource Allocation: Uncertainty about which metrics require priority monitoring


This project addresses these gaps through data-driven insights.

Key Findings


40.33% of samples are potable, 59.67% unsafe for consumption
Average pH: 7.09 (neutral, within safe range 6.5-8.5)
Average Conductivity: 426.53 µS/cm (indicates dissolved minerals)
Critical Parameters Analyzed: pH, hardness, conductivity, chloramines, organic carbon, sulfates, trihalomethanes, turbidity


Dataset


Total Samples: 2,011 water quality records
Features: 10 parameters (pH, hardness, solids, chloramines, organic carbon, sulfate, trihalomethane, turbidity, potability)
Data Source: Water quality monitoring data
Missing Values: Handled through imputation and statistical methods


Methodology

SQL → Python → Power BI Pipeline


Data Cleaning (Python): Removed duplicates, handled missing values, standardized measurements
Exploratory Data Analysis: Distribution analysis, correlation studies, parameter relationships
Statistical Analysis: Identified key potability indicators through variance analysis
Interactive Visualization: Power BI dashboard for stakeholder decision-making


Files in Repository


Water_Potability.ipynb - Complete Jupyter notebook with EDA and visualizations
water_potability.csv - Raw dataset
Water_Potability_Cleaned.csv - Cleaned dataset ready for analysis
Water_potability.pbix - Interactive Power BI dashboard
README.md - Project documentation


Key Insights


pH-Potability Correlation: Neutral pH (6.8-7.4) shows highest potability rate
Hardness Impact: High hardness (>300 mg/L) correlates with non-potable status
Conductivity Patterns: Conductivity >500 µS/cm indicates mineral overload
Turbidity Relationship: Clear water (low turbidity) shows 2.3x higher potability rate


Technical Stack


Python: Pandas, NumPy, Matplotlib, Seaborn
SQL: Data extraction and aggregation
Power BI: Interactive dashboards and stakeholder reporting
Statistical Tools: Correlation analysis, distribution analysis


Business Impact


Enables proactive contamination detection
Supports regulatory compliance reporting
Guides resource allocation for quality monitoring
Provides evidence-based standards for water treatment


Author

Shashvat Prajapati | Data Analyst 
