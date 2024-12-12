Welcome to the Mini-Projects wiki! Here Akshay and Pablo will be documenting their weekly meetings, their insights, issues and decisions along the project.

# Project Journal 

## Weekly #01 (19/11/2024) - Project Kick off 
- Discussion
  - Goals and scope defined (as team and project in specific).
  - Toolkit to be used
  - ML System to be used (Model + Dataset)

- Decisions:
  - The problem for this project will be to train a supervised model for text classification (SPAM vs HAM) over SMS messages.
  - SMS Collection gathered from https://archive.ics.uci.edu/dataset/228/sms+spam+collection
  - Every project, the owner of the repository will be switched.

## Weekly #02 (26/11/2024)
- Change Vectorization 
- Try SMOTE over vectors

## Weekly #03 (03/12/2024)
---- Suspended due to holidays

## Weekly #04 (11/12/2024)
- Discussion:
  - Results SVM vs NB Multinomial grid search: NB outperformed SVM.
  - It was applied CV over NB Multinomial, getting worst average results for all indicators compared with Test dataset results.
 
- Decisions:
  - We are keeping NB and its best hyperparameter combination for this classification task.
  - To address the differences between CV results and test results:
    1. Revision in the preprocessing pipeline to check consistency on prepro tasks over test and train dataset.
    2. Change the proportion of the training/test dataset to 70/30.
    3. It problem persists, a statistical test will be conducted (ANOVA or Bootstrap Resampling) for significance evaluation.





