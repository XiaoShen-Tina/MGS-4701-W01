<!-- M2: Data Collection and Preparation — START -->

# Data Collection and Preparation

This stage establishes the candidate dataset for the analysis of Business Analyst (BA) and Data Analyst (DA) interview experiences. Data were collected from Nowcoder and Reddit in September 2026. A total of 1,377 initial records were retrieved, and 944 candidate posts were retained after preliminary data preparation. The unit of analysis is an individual post rather than an individual interview, interview round or question.

## Data Sources and Search Strategy

| Platform | Search Scope | Collection Method | Initial Records | Candidate Posts |
| --- | --- | --- | ---: | ---: |
| Nowcoder | 商业分析面经; 数据分析面经 | Browser-based HAR/JSON extraction | 795 | 394 |
| Reddit | r/analytics; r/datascience | Official Reddit API via PRAW | 582 | 550 |
| Total | | | 1,377 | 944 |

### Nowcoder Search Strategy

The Nowcoder search strategy combined role-related terms with the platform-specific term 面经 (interview experiences). The keyword selection was informed by Verma et al. (2019) and Kim et al. (2016).

Two search queries were used:

- 商业分析面经 (Business Analyst interview experiences)
- 数据分析面经 (Data Analyst interview experiences)

Role-based queries were selected to reduce the risk of overrepresenting specific assessment topics through skill-based searches.

### Reddit Search Strategy

Reddit data were collected from `r/analytics` and `r/datascience` using ten predefined search queries.

| Category | Search Queries |
| --- | --- |
| Role-based | Business analyst interview experience; data analyst interview experience; analytics internship interview |
| Interview topics | SQL interview; case study interview |
| AI tools | ChatGPT interview; AI tools interview; Copilot interview; GPT interview; LLM interview |

## Data Collection Procedures

### Nowcoder

A browser-based data collection method was employed:

1. Submit the two predefined search queries separately.
2. Manually visit all 20 accessible search result pages for each query and capture Fetch/XHR network responses.
3. Export the captured responses as HTTP Archive (HAR) files.
4. Parse the saved JSON responses using Python and verify pagination coverage.
5. Extract post records and export them into CSV files.

| Search Query | Pages Captured | Raw Records |
| --- | ---: | ---: |
| 商业分析面经 | 20/20 | 395 |
| 数据分析面经 | 20/20 | 400 |
| Total | 40/40 | 795 |

All 20 accessible search result pages were captured for each query, generating 795 raw search records.

### Reddit

Data were collected through the official Reddit API using PRAW (Python Reddit API Wrapper).

1. Connect to the Reddit API using PRAW.
2. Apply the ten predefined search queries to both target communities.
3. Retrieve posts dated between January 2023 and September 2026.
4. Extract available fields, including post titles, text and publication dates.
5. Export the collected records into CSV format.

This procedure initially generated 582 Reddit records.

## Data Cleaning and Preparation

Preliminary data cleaning was conducted separately for each platform before combining the candidate datasets.

| Processing Stage | Nowcoder | Reddit |
| --- | ---: | ---: |
| Initial records | 795 | 582 |
| Duplicate records removed | 52 | — |
| Records after deduplication | 743 | — |
| Records excluded by date filtering | 349 | — |
| Records removed during missing-value processing | — | 32 |
| Candidate posts retained | 394 | 550 |

For Nowcoder, 52 duplicate records were removed, leaving 743 unique posts. The dataset was then restricted to posts published between January 1, 2023 and September 22, 2026, resulting in 394 candidate posts.

For Reddit, 32 records were removed during missing-value processing, leaving 550 candidate posts.

The two datasets were subsequently combined, producing 944 candidate posts for relevance screening and variable construction.

## Preliminary Screening Criteria

The candidate dataset was prepared for subsequent relevance screening based on three criteria.

| Criterion | Definition |
| --- | --- |
| Role Match | The position falls within the BA/DA research scope. |
| Actual Interview | The post describes an interview or assessment that actually occurred. |
| Usable Detail | The post provides specific and usable information about the interview. |

These criteria distinguish relevant interview experience posts from general career discussions, interview preparation advice and unrelated job roles. Detailed coding rules and automated screening procedures are described in the Measurement and Variable Construction section.

## Files

| File | Description |
| --- | --- |
| `[Nowcoder collection filename]` | Python code for HAR/JSON parsing, pagination verification and CSV export. |
| `[Reddit collection filename]` | Reddit API data retrieval using PRAW. |
| `[Data preparation filename(s)]` | Deduplication, date filtering, missing-value processing and dataset preparation. |
| `raw data.xlsx` | Shared input workbook used for subsequent relevance screening and variable construction. |

## Running the Collection Code

To reproduce the data collection and preparation stage:

1. Capture Nowcoder search responses following the browser-based collection procedure described above.
2. Run the corresponding Python code to parse the HAR/JSON responses and export the collected records.
3. Configure authorized Reddit API credentials locally and run the Reddit collection code using PRAW.
4. Run the data preparation code to reproduce the documented cleaning and filtering procedures.
5. Prepare the combined candidate dataset for `Automated_Classification.ipynb`.

Reddit API credentials should be configured locally and should not be included in the public repository.

## Data Coverage and Limitations

The collected dataset constitutes a search-based, non-probability sample of publicly shared interview experience posts. It does not represent all BA/DA interviews conducted during the observation period.

Several limitations should be considered:

- Platform search results may not capture all relevant interview experiences.
- Candidates may selectively report interview experiences and assessment topics.
- Individual posts may describe multiple interview rounds without reporting every question asked.
- Nowcoder and Reddit employ different search strategies, limiting direct comparisons between platforms.
- Reddit queries explicitly targeted SQL, business cases and AI-related topics, which may influence the observed distribution of assessment topics.

The 944 candidate posts constitute the input dataset for the subsequent classification stage. The final descriptive analysis focuses on 387 Nowcoder posts classified as eligible.

<!-- M2: Data Collection and Preparation — END -->

---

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
