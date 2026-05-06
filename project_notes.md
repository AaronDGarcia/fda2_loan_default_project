# Loan Default Project Notes

This file is the working project record. It will be updated as decisions are made, experiments are run, and report material is developed.

## Decisions

### Decision 1: Local Validation Strategy

Chosen approach: Stratified 5-fold cross-validation.

Rationale: Stratified 5-fold cross-validation is a good balance between robustness and efficiency. It preserves the default/non-default class balance in each fold, which matters because the target is imbalanced at approximately 30% defaults and 70% non-defaults. It also gives a more stable estimate of ROC-AUC than a single train/validation split while remaining practical for repeated model comparisons.

Report note: We used stratified 5-fold cross-validation as the primary local validation method for comparing models. This matched the binary classification setting, handled class imbalance appropriately, and gave a consistent basis for comparing baseline and advanced models.

### Decision 2: Preprocessing Strategy

Chosen approach: Use simple, reproducible, model-appropriate preprocessing. For Logistic Regression, use median imputation followed by standardization with `StandardScaler`. For tree-based models, use median imputation where required and no scaling. When a boosted-tree library supports native missing-value handling, consider using that model-native behavior. Keep preprocessing inside sklearn `Pipeline` objects so that imputation and scaling are fit only on the training folds during cross-validation.

Rationale: The assignment features are anonymized numeric columns, so there is no obvious domain-based transformation or encoding to apply at the start. Scaling is important for Logistic Regression but generally unnecessary for tree-based models. Median imputation is simple and robust for numeric data. Using pipelines prevents validation leakage and closely matches the workflow demonstrated in class.

Report note: Baseline preprocessing was intentionally kept simple. Logistic Regression used median imputation and feature scaling, while tree-based models used imputation without scaling. All preprocessing was performed inside cross-validation pipelines to ensure that validation folds were not used when fitting preprocessing steps.

## Planned Workflow

1. Read the project instructions and define required deliverables.
2. Record project decisions before implementation.
3. Load and inspect the provided data files.
4. Summarize data shape, feature columns, target balance, missing values, and submission format.
5. Build a reproducible preprocessing and validation setup.
6. Fit the four required baseline models:
   - Logistic Regression
   - Random Forest
   - Histogram-Based Gradient Boosting
   - One modern boosted-tree model
7. Record local validation ROC-AUC for each baseline.
8. Run additional experiments to improve performance.
9. Track each major experiment in a summary table.
10. Train the final selected model.
11. Generate Kaggle submission files.
12. Record leaderboard results and select the final submission.
13. Write the final report using these notes, experiment results, and final code.

## Data And Validation Setup Notes

To be completed after data inspection.

Items to document:

- Data file names and row/column counts
- Feature column names and target column name
- Target balance
- Missing-value patterns
- Scaling decisions
- Encoding decisions, if any
- Validation procedure
- Random seeds
- Relationship between local validation scores and leaderboard scores

## Research And Outside Help Notes

To be updated throughout the project.

Items to document:

- AI tools used
- Documentation consulted
- Tutorials, examples, or forum posts consulted
- What was learned from each source
- Whether each source materially helped the project

Initial note: ChatGPT/Codex was used to read the assignment instructions, structure the project plan, maintain project notes, and support later code/report development. The student remains responsible for understanding and directing the submitted work.

## Experiment Tracking

To be completed during modeling.

| Experiment | Model | Preprocessing | Major Parameters / Design Changes | Local ROC-AUC | Leaderboard ROC-AUC | Conclusion |
|---|---|---|---|---:|---:|---|
| TBD | TBD | TBD | TBD | TBD | TBD | TBD |

## Report Draft Notes

To be completed as the project develops.

Sections required by the assignment:

- Introduction
- Data and Validation Setup
- Required Baseline Models
- Experimental Progression
- Experiment Tracking Table
- Research and Outside Help
- Final Model and Final Submission
- Reflection
