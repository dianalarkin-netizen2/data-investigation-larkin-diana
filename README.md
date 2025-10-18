# Diana Larkin's Midterm project for ISYS 312U

**Colab Notebook Link:** https://colab.research.google.com/drive/1dww4lSFX2bFO1-XhRlmKllWy6nH33phU?usp=sharing

## Assignment Details:

Career-Focused Data Investigation
Comprehensive Data Analytics Assignment
Submission Format: GitHub Repository with Jupyter Notebook

**Project Overview**

In this comprehensive assignment, you will demonstrate mastery of concepts from Modules 1-6 by conducting a complete data analytics investigation on a real-world dataset relevant to your career field. This project challenges you to tackle the complex, messy reality of real-world data while demonstrating both technical proficiency and analytical thinking.

Unlike simple visualization exercises, this assignment requires you to make thoughtful decisions about data quality, engineer meaningful features from domain knowledge, and communicate insights that could inform actual business or research decisions in your field of interest.

**Learning Objectives**

Upon completion of this assignment, you will demonstrate your ability to:

Execute the Complete Data Analytics Process: Apply the Ask-Prepare-Process-Analyze-Share-Act framework on a complex, real-world dataset
Navigate Data Quality Challenges: Identify, document, and address multiple data quality issues using appropriate cleaning techniques
Engineer Meaningful Features: Create derived variables that enhance analytical value using domain knowledge
Conduct Rigorous Exploratory Analysis: Uncover patterns, relationships, and insights through systematic visual and statistical exploration
Communicate Professional Insights: Present findings in a clear, compelling manner suitable for stakeholders in your chosen field

**Assignment Requirements**

**1. Dataset Selection and Justification (15 points)**

Requirements:

*  Choose a dataset from Kaggle with minimum 500 rows and 8 variables
*  Dataset must be relevant to your intended career field (business, healthcare, finance, marketing, sports, technology, etc.)
*  Include at least 3 categorical variables and 4 numerical variables
*  Should contain realistic data quality issues (missing values, outliers, inconsistencies)


**Deliverables:**

*  Career Relevance Justification (200-300 words): Explain why this dataset is relevant to your career goals and what business/research questions it could help answer
*  Data Dictionary: Create a comprehensive table describing each variable, its type, expected range/categories, and business meaning
*  Source Documentation: Include Kaggle URL, dataset creator, original collection methodology, and any known limitations

**2. Data Quality Assessment and Documentation (20 points)**

Requirements:

*  Conduct a systematic examination of data quality issues
*  Document problems found with specific examples and counts
*  Assess completeness, accuracy, consistency, and validity

**Deliverables:**

*  Data Quality Report: Create a structured assessment covering:
    * Missing data patterns (which variables, how much, any patterns?)
    * Duplicate records (exact duplicates vs. potential duplicates)
    * Outliers and anomalies (statistical and logical outliers)
    * Inconsistencies (formatting, categories, data entry errors)
    * Data type issues (incorrect types, mixed formats)
*  Impact Analysis: For each issue found, briefly explain its potential impact on analysis

**3. Comprehensive Data Cleaning (25 points)**

Requirements:

*  Address all identified data quality issues with documented rationale
*  Use appropriate techniques from Modules 3-4
*  Make decisions that preserve analytical value while improving data quality
  
Deliverables:

*  Cleaning Implementation: Clean code with clear comments explaining each decision
*  Decision Justification: For each major cleaning decision, explain:
    * What method you chose (e.g., mean imputation vs. deletion)
    * Why you chose it over alternatives
    * What assumptions you're making
*  Before/After Comparison: Show summary statistics or counts demonstrating the impact of cleaning

**4. Strategic Feature Engineering (20 points)**

Requirements:

*  Create 4-5 meaningful derived variables using domain knowledge
*  Go beyond simple calculations to features that provide business insight
*  Use techniques from Module 4 (date extractions, ratios, categorical groupings, etc.)

Deliverables:

*  Feature Creation: Clean, commented code creating new variables
*  Business Rationale: For each engineered feature, explain:
    * What business insight it captures
    * How it might be useful for decision-making in your field
    * Any domain knowledge that informed its creation
*  Feature Documentation: Update your data dictionary to include new variables
  
**5. Thorough Exploratory Data Analysis (30 points)**

Requirements:

*  Create 6-8 high-quality visualizations exploring different aspects of the data
*  Include both univariate and bivariate analysis
*  Follow visualization best practices from Module 5
  
Deliverables:

*  Distribution Analysis: Explore the distribution of key variables (histograms, box plots, etc.)
*  Relationship Exploration: Investigate relationships between variables (scatter plots, correlation analysis, grouped comparisons)
*  Pattern Detection: Look for interesting patterns, trends, or anomalies in the data
*  Professional Visualizations: Each chart should have:
    * Clear, descriptive titles
    * Proper axis labels and units
    * Appropriate chart types for the data
    * Clean formatting and readable fonts
*  Interpretation: For each visualization, provide 2-3 sentences explaining what insights it reveals
  
**6. Business Insights Report (25 points)**

Requirements:

*  Synthesize your analysis into actionable insights for stakeholders in your career field
*  Focus on findings that could inform real business or research decisions
*  Write for a professional audience

Deliverables:

*  Executive Summary (300-400 words): High-level overview of key findings suitable for busy executives
*  Detailed Findings (600-800 words): Deeper dive into 3-4 major insights with supporting evidence
*  Recommendations (200-300 words): Specific, actionable recommendations based on your analysis
*  Limitations and Next Steps (150-200 words): Acknowledge limitations of your analysis and suggest future research directions


## How to Reproduce the Analysis

**Project Overview**

This project explores patterns in traffic accident data with a focus on weather conditions, time of day, and infrastructure features such as traffic signals, crossings, and junctions. The goal is to uncover relationships between environmental factors and accident severity, duration, and location context, using visualizations, statistical testing, and logistic regression modeling.

The analysis includes:

*  Feature engineering for time, duration, and weather grouping
*  Visual exploration of accident frequency and severity
*  Statistical testing to assess relationships between variables
*  Predictive modeling to estimate infrastructure presence based on weather

**Analysis Reproduction**
1. Prepare the Dataset

*  Load the accident dataset and confirm it includes key fields: timestamps, weather conditions, severity, and infrastructure flags.
*  Convert timestamp fields to datetime format for feature extraction.

2. Engineer Features

*  Extract hour of day, day of week, and month from the start time.
*  Create a flag for nighttime accidents based on hour.
*  Calculate accident duration in minutes.
*  Group detailed weather conditions into broader categories (e.g., Rain, Snow, Fog).

3. Visualize Patterns

*  Create box plots to compare daily accident counts by weather group and by month.
*  Use histograms to show accident frequency by hour and weekday.
*  Plot accident duration by severity level to explore distributional differences.

4. Run Statistical Tests

*  Use a Chi-Square test to assess whether accident severity distributions differ significantly between day and night.

5. Build Predictive Models

*  Train logistic regression models to predict the presence of traffic signals, crossings, and junctions based on weather conditions.
*  Evaluate model performance using accuracy, precision, recall, and F1-score.
*  Interpret model coefficients as odds ratios to understand the influence of each weather type.

6. Summarize Insights

*  Highlight which weather conditions are most associated with infrastructure features.
*  Discuss how severity shifts between day and night.
*  Note where models perform well and where they struggle, especially with class imbalance.

