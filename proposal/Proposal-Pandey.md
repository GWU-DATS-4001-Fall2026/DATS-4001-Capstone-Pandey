# Capstone Proposal

## Aquatic Wildlife at Risk. Analysis of Species Conservation Status and Environmental Conditions

### Proposed by: Varun Pandey

### Email: varun.pandey@gwmail.gwu.edu

### Advisor: Angelica M. Walker

### George Washington University, Data Science Program



## 1\. Objective

The goal of this project is to use my data science knowledge to analyze patterns in aquatic wildlife conservation status and identify ecological and environmental factors associated with species that are at greater risk. I will use visualizations and conservation related information to help raise awareness of aquatic biodiversity and problems that vulnerable species face.

Learning goals or objectives:

* Analyze the distribution of aquatic species and their respective conservation status.
* Use that to investigate how metrics such as size, age, depth, water temperature, salinity, or habitat types are associated with that conservation status.
* Create some machine learning model to predict conservation status for species.
* Find what features contribute the most to the model predictions.
* Create a timeframe and see how much the wildlife observations have changed over that time. The dataset's time frame is 2000-2024.
* Create clear visualizations that are more for general populations to see and learn.

Components that I will use:

* Data cleaning and preprocessing with python, pandas, numpy
* Exploratory data analysis with pandas, matplotlib, seaborn
* Statistical analysis and machine learning with scikit-learn
* Data visualization with matplotlib, seaborn, plotly, altair
* Use accuracy, precision, confusion matricies, recall for evaluating models.
* Final presentation poster visualization and findings.

## 2\. Dataset

The dataset is the Aquatic Wildlife Atlas that contains about 200,000 aquatic wildlife observation records which cover over 100 species and have multiple different aquatic environments. Some variables for example are species, habitat type, biome, depth, latitude/longitude, IUCN conservation status, etc. I think that I might have to verify that the information is correct with the IUCN Red List and other wildlife information sites.

## 3\. Rationale

Aquatic habitats and ecosystems make up a large part of Earth's biodiversity and it makes it important to conserve these habitats. IUCN contains large amounts of conservation data but it can get difficult with understanding the patterns of species vulnerability and environmental characteristics that threatened wildlife face when the general public look at it. The project's purpose is to provide an analysis using data of aquatic wildlife observations to communicate conservation awareness. It will identify which characteristics and environmental conditions are associated with different conservation statuses and how machine learning can help identify these patterns. I would like the main outcome to be easily accessible visualizations that turns the data analysis into information that non specialist audiences can view. 

## 4\. Approach

* Research - verify data is real, see how IUCN conservation statues were assigned, review conservation websites to get a overall knowledge of what I am working with
* Data Cleaning and Preprocessing - inspect missing values, duplicates, inconsistent records, drop null values. Find potential outliers and prepare variables for machine learning analysis.
* Exploratory data analysis - see observation trends from 2000-2024, analyze the distribution of species and conservation statuses, find differences between aquatic species groups and find relationships between environmental variables and conservation statuses.
* Feature Engineering - zone depth categories, taxonomic group variables, body size categories, temporal features (possibly)
* Statistical analysis - relationships between conservation status and relevant variables
* Predictive modeling - classification models for conservation status, use logistic regression, decision trees, random forests and possibly other models. Use appropriate classification metrics to evaluate models.
* Model interpretation - find which models are most important to model predictions and which show meaningful environmental patterns.
* Visualization - create charts based on conservation findings, make easy to read visuals for general audiences and avoid overly technical results.
* Final presentation - Poster presentation that has a research question, methods, findings, visualizations, overall conservation implications and limitations.

## 5\. Timeline

1. Planning, research, and understanding (Weeks 1-2)

   1. research conservation and IUCN classifications, find additional helpful datasets, finish research question.
2. Data collection, pre-processing, and preliminary analysis (Weeks 3-5)

   1. clean and preprocess the dataset. perform exploratory analysis and some preliminary visuals.
3. Predictive modeling and feature engineering (Weeks 6-7)

   1. find relevant features and begin statistical analysis. Check model findings and analyze feature importance.
4. Documentation, data visualization, ethics review, and report generation (Weeks 8-10)

   1. full model results, final visuals, finish statistical analyses, begin poster presentation work.
5. Deployment, fine-tuning, presentations, and final deliverable submission (Weeks 11-14)

   1. Finish poster and develop the final presentation deliverables.

## 6\. Expected number of students

Only one student. 

## 7\. Possible Issues

I think that I will need to make sure the data is valid and real. There might be some species that are overrepresented in the data. Missing values and inconsistent data could be a problem as well. 

