<h1 align="center">THE COST OF A BREATH</h1>

<h3 align="center">Comprehending the consequences of smoking through data and predictive analytics.</h3>

<p align="center">
  <img src="images/github_banner.png" width="100%" alt="The Cost of a Breath">
</p>

---

**The Cost of a Breath** is a healthcare analytics and data science
project exploring the relationship between cigarette smoking,
human health and longevity through descriptive analytics,
predictive modelling and interactive data visualization.

Using publicly accessible medical research datasets, Python
and Microsoft Power BI, the project aims to investigate health
complications associated with smoking, estimate future health
risks, uncover influential risk factors and explore the potential
health benefits of smoking cessation.

By combining machine learning, survival analysis and explainable
AI with creative visual storytelling, the project seeks to bridge
the gap between complex medical research and public understanding,
making the consequences of smoking measurable, interpretable
and accessible

---

## Problem Statement

Traditional smoking awareness materials predominantly communicate
general health risks without demonstrating how smoking intensity,
exposure duration, demographic characteristics and existing
medical conditions influence individual risk.

There is an opportunity to communicate these relationships through
an interactive analytical platform that combines historical
evidence, statistical analysis and predictive modelling, while
clearly distinguishing associations from causal relationships.

---

## 03. Proposed Solution

Develop an interactive predictive healthcare dashboard that
integrates medical research data with advanced machine learning
models to:

- Investigate smoking related health outcomes.
- Identify relationships between smoking exposure and disease.
- Estimate future health risks where longitudinal data permits.
- Identify influential risk factors using explainable AI.
- Explore scientifically supported smoking cessation scenarios.
- Communicate complex medical information through creative
  data visualization.

### Technical Architecture

Public Research Datasets
          ↓
Data Collection and Integration
          ↓
Python / Jupyter Notebook
          ↓
Data Cleaning and Feature Engineering
          ↓
Exploratory Data Analysis
          ↓
Machine Learning and Survival Analysis
          ↓
Model Evaluation and Explainable AI
          ↓
Prediction Dataset
          ↓
Microsoft Power BI
          ↓
Interactive Predictive Healthcare Dashboard

---

## 04. Project Scope

### General Requirements

| Component | Scope |
|---|---|
| Project Type | Healthcare Analytics and Data Science |
| Primary Objective | Predictive Modelling and Creative Visualization |
| Dashboard Pages | 3 |
| Data Accessibility | Freely Accessible Research Datasets |
| Programming Language | Python |
| Development Environment | Jupyter Notebook |
| Visualization Platform | Microsoft Power BI |
| Prediction Timeframes | Multiple, subject to data availability |
| Personal Risk Simulator | Subject to model validation |
| Smoking Cessation Scenarios | Where scientifically supported |
| Target Audience | General Public and Data Science Recruiters |

### Health Outcomes to Investigate

| Category | Potential Health Outcomes |
|---|---|
| Respiratory Health | COPD, emphysema and chronic bronchitis |
| Cancer | Lung cancer and other available cancer outcomes |
| Cardiovascular Health | Heart disease, hypertension and stroke |
| Physical Wellbeing | Fatigue, low energy and physical limitations |
| Mental Wellbeing | Depressive symptoms |
| Mortality | All cause and available cause specific mortality |

The final health outcomes and prediction capabilities will
depend on dataset availability, quality and model feasibility.

---

## 05. Proposed Dashboard Pages

### Page 01. The Silent Damage

<img src="images/silent_damage.jpg" width="250">

Smoking exposure, population characteristics, health
complications, symptom correlations and disease prevalence.

**Proposed Analytical Components**

- Smoking prevalence
- Average cigarette consumption
- Cumulative smoking exposure
- Disease prevalence by smoking status
- Demographic segmentation
- Fatigue and smoking exposure correlation
- Health outcome distribution
- Comparative cohort analysis

---

### Page 02. Beyond the Smoke

<img src="images/beyond_the_smoke.jpg" width="250">

Predictive risk estimates, survival curves, risk stratification,
feature importance and model performance.

**Proposed Analytical Components**

- Predicted disease probabilities
- Mortality risk prediction
- Survival probability curves
- Predictive risk heatmaps
- Population risk stratification
- Machine learning feature importance
- SHAP explainability
- Model performance and validation metrics

---

### Page 03. The Turning Point

<img src="images/turning_point.png" width="250">

Interactive risk simulation, smoking cessation scenarios
and comparisons of scientifically supported health outcomes.

**Proposed Analytical Components**

- Interactive health risk simulator
- Smoking exposure parameters
- Quit versus continue smoking scenarios
- Estimated risk trajectories
- Comparative health outcomes
- Evidence based recovery timelines
- Potential health benefits of smoking cessation

---

## 06. Data Sources

The following publicly accessible research datasets form
the proposed data collection strategy.

Dataset selection remains subject to a feasibility audit.

### 6.1 RAND Health and Retirement Study

**Provider:** University of Michigan and RAND Corporation

**Data Type:** Longitudinal

**Access:** Free registration

The RAND Health and Retirement Study contains repeated
observations of individuals, including demographic
characteristics, health conditions, lifestyle behaviours
and mortality information.

The dataset will be investigated for its suitability in
modelling future health outcomes and disease progression.

[Access RAND HRS Longitudinal Dataset](https://www.rand.org/well-being/social-and-behavioral-policy/centers/aging/dataprod/hrs-data.html)

### 6.2 National Health and Nutrition Examination Survey

**Provider:** Centers for Disease Control and Prevention (CDC)

**Data Type:** Cross Sectional

**Access:** Free public download

NHANES contains demographic information, medical examinations,
laboratory measurements, health questionnaires and smoking
behaviour data.

The dataset will support exploratory analysis, health outcome
classification and the investigation of relationships between
smoking exposure and existing health conditions.

[Access NHANES Data Repository](https://wwwn.cdc.gov/nchs/nhanes/)

### NHANES Component Datasets

The following files represent the 2017 to 2018 survey cycle.
The final survey cycles will be selected during the feasibility
audit.

| Dataset | Description | Source |
|---|---|---|
| DEMO_J | Demographic characteristics | [Access](https://wwwn.cdc.gov/Nchs/Data/Nhanes/Public/2017/DataFiles/DEMO_J.htm) |
| SMQ_J | Cigarette consumption and smoking history | [Access](https://wwwn.cdc.gov/Nchs/Data/Nhanes/Public/2017/DataFiles/SMQ_J.htm) |
| MCQ_J | Medical conditions and disease history | [Access](https://wwwn.cdc.gov/Nchs/Data/Nhanes/Public/2017/DataFiles/MCQ_J.htm) |
| DPQ_J | Fatigue, low energy and depressive symptoms | [Access](https://wwwn.cdc.gov/Nchs/Data/Nhanes/Public/2017/DataFiles/DPQ_J.htm) |
| COT_J | Biological indicators of nicotine exposure | [Access](https://wwwn.cdc.gov/Nchs/Data/Nhanes/Public/2017/DataFiles/COT_J.htm) |
| BPX_J | Blood pressure measurements | [Access](https://wwwn.cdc.gov/Nchs/Data/Nhanes/Public/2017/DataFiles/BPX_J.htm) |
| BMX_J | BMI and physical measurements | [Access](https://wwwn.cdc.gov/Nchs/Data/Nhanes/Public/2017/DataFiles/BMX_J.htm) |

### 6.3 CDC Linked Mortality Files

**Provider:** Centers for Disease Control and Prevention (CDC)

**Data Type:** Longitudinal Mortality Follow Up

**Access:** Free public download

The Linked Mortality Files connect eligible NHANES participants
with subsequent mortality outcomes.

These records provide follow up duration, mortality status
and available cause of death information required for
survival analysis and mortality risk modelling.

[Access Linked Mortality Dataset](https://www.cdc.gov/nchs/linked-data/mortality-files/)

[Access Public Data Files](https://ftp.cdc.gov/pub/Health_Statistics/NCHS/datalinkage/linked_mortality/)

---

## 07. Data Integration Strategy

NHANES component datasets will be integrated using the unique
participant identifier, SEQN, within the appropriate survey cycle.

Eligible NHANES participants will subsequently be linked with
compatible CDC Linked Mortality records to introduce longitudinal
mortality outcomes.

RAND HRS will be analysed as a separate longitudinal cohort
because it contains different study participants.

The analytical outputs generated from these datasets will be
integrated within the Power BI dashboard without incorrectly
merging unrelated individual records.

### Integration Structure

NHANES Demographics
NHANES Smoking
NHANES Medical Conditions
NHANES Laboratory Measurements
NHANES Physical Measurements
          ↓
Integration Using SEQN
          ↓
Integrated NHANES Dataset
          ↓
Compatible CDC Linked Mortality Records
          ↓
Classification and Survival Analysis
          ↓
Power BI Dashboard

RAND HRS Longitudinal Dataset
          ↓
Independent Longitudinal Analysis
          ↓
Power BI Dashboard

---

## 08. Proposed Machine Learning Methodology

| Technique | Purpose |
|---|---|
| Logistic Regression | Baseline health outcome classification |
| Random Forest | Nonlinear health outcome classification |
| XGBoost | Advanced predictive classification |
| Cox Proportional Hazards | Survival and mortality risk modelling |
| Random Survival Forest | Nonlinear survival prediction |
| Kaplan Meier Estimation | Survival probability estimation |
| SHAP | Explainable artificial intelligence |

Final model selection will depend on the characteristics
of the available datasets and outcome variables.

### Model Evaluation

- Accuracy
- Precision
- Recall
- F1 Score
- ROC AUC
- Precision Recall AUC
- Confusion Matrix
- Concordance Index
- Brier Score
- Calibration Curves

Evaluation metrics will be selected according to the
classification or survival modelling task.

---

## 09. Technology Stack

| Technology | Purpose |
|---|---|
| Python | Data processing and machine learning |
| Jupyter Notebook | Analytical development environment |
| Pandas | Data manipulation |
| NumPy | Numerical computation |
| Matplotlib | Statistical visualization |
| Seaborn | Exploratory data visualization |
| Scikit Learn | Machine learning and model evaluation |
| XGBoost | Advanced classification |
| Lifelines | Survival analysis |
| Scikit Survival | Machine learning based survival analysis |
| SHAP | Model explainability |
| Microsoft Power BI | Interactive dashboard development |
| DAX | Analytical measures and calculations |
| Power Query | Data transformation |
| GitHub | Version control and project documentation |

---

## 10. Visual Design Identity

The dashboard will follow a futuristic, minimalist and
monochromatic visual identity.

### Colour Palette

| Colour | HEX Code |
|---|---|
| Pure Black | #000000 |
| Charcoal Black | #141414 |
| Dark Grey | #262626 |
| Medium Grey | #808080 |
| Light Grey | #D9D9D9 |
| Pure White | #FFFFFF |
| Muted Brown | #8B6B57 |

### Design Principles

- Minimalist interface
- Monochromatic visualizations
- Restrained brown accents
- Crisp white typography
- Thin borders and subtle dividers
- Conceptual medical imagery
- Consistent visual hierarchy
- No cream colours
- No excessive neon or decorative colours

---

## 11. Final Deliverables

- Interactive Power BI Dashboard
- Jupyter Notebook
- Data Cleaning and Integration Pipeline
- Exploratory Data Analysis
- Trained and Evaluated Machine Learning Models
- Explainable AI Analysis
- Technical Project Documentation
- GitHub Repository
- LinkedIn Project Publication

---

## 12. Project Limitations

- Cross sectional data cannot independently establish future
  disease incidence.

- Future disease predictions require suitable longitudinal
  outcome data.

- Detailed lung cancer incidence information has not yet been
  confirmed within the freely accessible datasets.

- Smoking cessation scenarios require supporting scientific
  evidence and appropriate statistical methodology.

- Associations identified through machine learning do not
  necessarily establish causation.

- Predictions may not generalize to populations outside the
  original study cohorts.

- Individual risk estimates require appropriate validation
  and calibration.

- The dashboard is intended for educational and research
  purposes rather than clinical diagnosis.

---

## 13. Project Roadmap

- [x] Project Concept and Naming
- [x] Project Scope Definition
- [x] Dashboard Visual Identity
- [x] Dashboard Design Concepts
- [x] GitHub Repository Creation
- [x] Project Image Collection
- [ ] Dataset Feasibility Audit
- [ ] Final Dataset Selection
- [ ] Data Acquisition
- [ ] Data Quality Assessment
- [ ] Data Cleaning
- [ ] Data Integration
- [ ] Feature Engineering
- [ ] Exploratory Data Analysis
- [ ] Machine Learning Development
- [ ] Survival Analysis
- [ ] Model Evaluation and Validation
- [ ] Explainable AI Implementation
- [ ] Prediction Dataset Generation
- [ ] Power BI Data Modelling
- [ ] Dashboard Development
- [ ] Dashboard Testing and Validation
- [ ] Final Technical Documentation
- [ ] Project Publication

---

## 14. Project Status

**Current Phase:** Research and Dataset Feasibility

**Status:** In Development

---

*THE COST OF A BREATH*

*Understanding the consequences of smoking through data.*
