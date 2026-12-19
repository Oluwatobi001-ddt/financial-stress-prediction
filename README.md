\# Financial Stress Prediction



\## Project Overview



This project focuses on developing a supervised machine learning model to predict whether a customer is likely to experience liquidity stress within the next 30 days using historical mobile money transaction and customer behavioural data.



The project applies exploratory data analysis (EDA), feature engineering, data preprocessing and supervised machine learning techniques to identify patterns associated with liquidity stress and develop a predictive classification model.



The problem is formulated as a \*\*binary classification task\*\*, using the target variable `liquidity\_stress\_next\_30d`:



\- `1` – Liquidity stress

\- `0` – No liquidity stress



The project uses customer demographic information, transaction behaviour, recorded mobile money inflows and outflows, account balance information and six-month transaction trends to develop predictive features.



\## Project Objectives



\- Understand the structure and characteristics of the training and test datasets.

\- Assess data quality, including missing values, data types, duplicate records and potential inconsistencies.

\- Conduct exploratory data analysis to examine customer characteristics and financial behaviour associated with liquidity stress.

\- Engineer additional features from monthly transaction activities and historical financial patterns.

\- Prepare the dataset for supervised machine learning.

\- Develop and compare selected classification algorithms using original and expanded feature sets.

\- Tune the best-performing baseline model to improve predictive performance.

\- Examine classification thresholds to balance Precision and Recall.

\- Train the selected model using the complete labelled training dataset and generate predictions for the unseen test dataset.



\## Project Workflow



The project follows these main stages:



1\. \*\*Dataset Understanding and Data Quality Assessment:\*\* Examining dataset dimensions, data types, missing values, numerical ranges, duplicate records, customer IDs and target variable distribution.



2\. \*\*Exploratory Data Analysis (EDA):\*\* Investigating five major areas:

&#x20;  - Target variable distribution and customer profile.

&#x20;  - Customer transaction behaviour.

&#x20;  - Cash inflows, outflows and average daily balances.

&#x20;  - Six-month transaction trends.

&#x20;  - Differences in observed patterns between customers with and without liquidity stress.



3\. \*\*Feature Engineering:\*\* Expanding the original 182 predictors to 234 predictors through the creation of 52 additional features, including:

&#x20;  - Monthly transaction features.

&#x20;  - Six-month aggregated financial features.

&#x20;  - Temporal change features.

&#x20;  - Month-to-month financial variability features.



4\. \*\*Data Preprocessing:\*\* Preparing the data for modelling through stratified training-validation splitting, numerical and categorical feature identification, missing-value imputation, categorical encoding and numerical scaling where required.



5\. \*\*Model Development:\*\* Developing and comparing four supervised classification algorithms using both the original and expanded predictor sets:

&#x20;  - Logistic Regression

&#x20;  - Random Forest

&#x20;  - Extra Trees

&#x20;  - HistGradientBoosting



6\. \*\*Model Evaluation:\*\* Comparing model performance using Log Loss and ROC-AUC, alongside additional metrics such as Accuracy, Precision, Recall, F1-score, PR-AUC and Brier Score. Training and validation performance were also examined to assess potential overfitting.



7\. \*\*Hyperparameter Tuning:\*\* Applying RandomizedSearchCV with stratified cross-validation to optimise the best-performing baseline model, HistGradientBoosting.



8\. \*\*Classification Threshold Selection:\*\* Generating five-fold out-of-fold predicted probabilities and examining candidate thresholds. A threshold of 0.25 achieved the highest F1-score among the evaluated thresholds.



9\. \*\*Final Model Training and Prediction:\*\* Retraining the tuned HistGradientBoosting model using all 40,000 labelled training observations and generating predictions for the 30,000 observations in the unseen test dataset.



\## Model Performance



The expanded HistGradientBoosting model achieved the strongest baseline validation performance among the four algorithms evaluated.



Following hyperparameter tuning, the model achieved the following validation results:



| Evaluation Metric | Tuned Model |

|---|---:|

| Log Loss | 0.27437 |

| ROC-AUC | 0.88925 |

| PR-AUC | 0.63751 |

| Accuracy | 0.88488 |

| Precision | 0.73445 |

| Recall | 0.36417 |

| F1-score | 0.48691 |

| Brier Score | 0.08320 |



The tuned model improved on the baseline expanded HistGradientBoosting model in Log Loss, ROC-AUC, PR-AUC, Accuracy, Recall, F1-score and Brier Score.



For final threshold selection, five-fold stratified out-of-fold predictions were generated across the 40,000 labelled training observations. A classification threshold of \*\*0.25\*\* achieved the highest F1-score among the thresholds evaluated.



At this threshold, the out-of-fold classification results were:



| Evaluation Metric | OOF Result |

|---|---:|

| Precision | 0.54660 |

| Recall | 0.65783 |

| F1-score | 0.59708 |



These out-of-fold results were used to guide threshold selection. They should not be interpreted as independent test performance because the same out-of-fold observations were used for threshold selection and threshold-specific performance reporting.



\## Repository Structure



The repository is organised into the following directories:



\- `Data/` – Contains the training and test datasets, where included or made available.

\- `Notebooks/` – Contains the main Jupyter Notebook (`.ipynb`) and its HTML export, documenting the complete project workflow.

\- `models/` – Contains model comparison results, hyperparameter tuning results, saved model files in Joblib format and final test prediction files in CSV format.

&#x20; - `baseline\_comparison\_v2/`

&#x20; - `hyperparameter\_tuning/`

&#x20; - `final\_model/`

\- `visualisations/` – Contains visualisations generated during exploratory data analysis.



\## Technologies Used



\- \*\*Python\*\* – Main programming language.

\- \*\*Pandas\*\* – Data manipulation and analysis.

\- \*\*NumPy\*\* – Numerical computations.

\- \*\*Matplotlib\*\* – Data visualisation.

\- \*\*Seaborn\*\* – Statistical data visualisation.

\- \*\*Scikit-learn\*\* – Data preprocessing, model development, evaluation, cross-validation and hyperparameter tuning.

\- \*\*Joblib\*\* – Saving and loading trained machine learning models.

\- \*\*JupyterLab\*\* – Interactive development environment.



\## Project Deliverables



The repository contains:



\- The complete Jupyter Notebook (`.ipynb`) and its HTML export.

\- Exploratory data analysis visualisations.

\- Baseline model comparison results.

\- Training and validation evaluation results.

\- Hyperparameter search results and selected model parameters.

\- The saved tuned HistGradientBoosting model.

\- The final HistGradientBoosting model trained on the complete labelled training dataset.

\- Test dataset predicted probabilities.

\- Final test predictions containing both predicted probabilities and binary classifications.



The final binary classification file applies the selected threshold of 0.25 to the predicted probabilities.



\## Business Applications



The developed model has potential applications in mobile money operations, digital financial services and microfinance institutions.



It could support:



\- Early identification of customers who may be at risk of liquidity stress.

\- Customer risk segmentation based on predicted probabilities.

\- Targeted financial education and customer support interventions.

\- Business planning and resource allocation.

\- Development of financial products that support customers' liquidity management.



The model is intended as a decision-support tool. Its predictions should not be used as the sole basis for consequential financial decisions without further validation and appropriate human oversight.



\## Limitations



\- The supplied test dataset contains no observed target labels; therefore, independent test performance metrics could not be calculated.

\- The out-of-fold threshold-specific results may be subject to selection optimism because the same observations were used to select and assess the threshold.

\- The engineered transaction features represent selected recorded mobile money activities, not complete measures of customers' income, expenditure or overall financial position.

\- The target variable is imbalanced, with 85% of observations belonging to the no-stress class and 15% to the liquidity-stress class.

\- Further independent validation, fairness assessment, threshold optimisation based on business costs and performance monitoring would be necessary before practical deployment.



\## Conclusion



This project demonstrates the application of conventional supervised machine learning techniques to predicting customer liquidity stress using historical mobile money transaction and behavioural data.



Through exploratory data analysis, feature engineering, model comparison and hyperparameter tuning, the project identified the expanded HistGradientBoosting classifier as the best-performing model among the algorithms evaluated.



The final model was trained on all 40,000 labelled training observations and used to generate predicted probabilities and binary classifications for 30,000 unseen test observations.



Overall, the project provides a foundation for applying data-driven approaches to early liquidity-stress identification and targeted customer support, while highlighting the importance of model evaluation, threshold selection, data limitations and independent validation.

