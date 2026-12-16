# Measurement and Variable Construction

This part of the project converts interview experience posts into structured variables for the analysis of Business Analytics and Data Analytics interviews on Nowcoder. A 40-post pilot was used to refine the coding rules. Separate text classifiers were trained on 150 AI-assisted and reviewed reference posts and applied to the remaining 794 posts. The reference and predicted labels were combined into a dataset of 944 posts, from which 387 Nowcoder posts classified as eligible were retained for descriptive analysis.

## Files

| File | Description |
| --- | --- |
| `Codebook_v1.0_Final.md` | Definitions and coding rules for the screening, assessment and supplementary variables. |
| `Pilot_Coding_40_Post.xlsx` | Trial coding records used to refine the codebook. |
| `Goldset.xlsx` | 150 reference posts and associated coding records. The `AI_Coded_150` sheet supplies the training labels. |
| `Automated_Classification.ipynb` | Text processing, model training, prediction and quality checks. |
| `all_944_learned_labels.csv` | Combined reference and model-generated labels for all 944 candidate posts. |

## Notebook Structure

| Section | Function |
| --- | --- |
| 0. Setup | Load the source and reference workbooks, assign record IDs and prepare the model inputs. |
| 1. Classification variables and model setup | Define the screening and assessment variables, text-processing function and TF-IDF/Linear SVM pipeline. |
| 2. Data quality checks | Check record alignment, missing fields, duplicates and the separation of the 150 reference posts from the 794 remaining posts. |
| 3. Cross-validation | Evaluate relevance classification against held-out reference labels and compare it with a platform-only baseline. |
| 4. Model training | Train separate classifiers for screening, interview assessment and supplementary variables where sufficient labels are available. |
| 5. Automated classification | Predict screening and assessment labels for the remaining 794 posts, retaining uncertain labels where appropriate. |
| 6. Combine reference and predicted labels | Merge the two sets into 944 records, preserve label origin and export the classification results. |
| 7. Nowcoder dataset | Select the 387 Nowcoder posts classified as eligible for subsequent analysis. |
| 8. Quality control | Flag potentially out-of-scope roles, incomplete text and model predictions requiring review. |

## Running the Code

The notebook uses `raw data.xlsx` and `Goldset.xlsx`. Keep `Goldset.xlsx` beside the notebook in `final/`; the shared raw workbook may be in `final/` or its parent directory. Preserve the original worksheet names and row order.

Install the dependencies using Python 3 (tested with Python 3.13.5):

```bash
python -m pip install jupyter numpy==2.3.5 scikit-learn==1.8.0 joblib==1.5.3 openpyxl==3.1.5
```

Open `Automated_Classification.ipynb` in Jupyter from `final/` and run all cells. Results are saved in `outputs/`, including `all_944_learned_labels.csv` and the filtered Nowcoder dataset.

## Data Interpretation

The labels describe content reported in the available posts, not every question asked during an interview. Some reference labels use a broader role criterion than the codebook; the retained sample therefore remains provisional. Cross-validation measures agreement with the reference labels and does not replace independent human validation.
