# Identify Customer Segments

This project analyzes real-world demographic data supplied by Bertelsmann partners AZ Direct and Arvato Finance Solution for a German mail-order business. The central objective is to uncover segments of the population that are most likely to respond positively to a marketing mailout and become customers. Using unsupervised learning, the general population data is grouped into clusters, which are then compared with the company’s existing customer base to determine which clusters represent core target audiences. Before modeling, the data must be explored, cleaned, and transformed into an analysis-ready format.

The workflow for the project is structured as follows:

- **Step 0 – Data loading**  
  Import the demographic and customer datasets into the analysis environment.

- **Step 1 – Preprocessing**  
  - Examine data quality, handle missing values, and correct or re-encode inconsistent entries.  
  - Engineer or consolidate features where helpful for downstream modeling.

- **Step 2 – Feature transformation**  
  - Standardize or scale numerical features and apply Principal Component Analysis (PCA).  
  - Interpret the principal components to understand the dominant patterns in the data.

- **Step 3 – Clustering and comparison**  
  - Apply a clustering algorithm to the transformed demographic data.  
  - Compare cluster distributions between the customer dataset and the general population to identify attractive or unattractive segments.

## Requirements

The analysis is implemented in Python 3 using a Jupyter Notebook environment. The core libraries include:

- NumPy  
- pandas  
- scikit-learn  
- Matplotlib (for visualizations)  
- Seaborn (for visualizations)

Using the Anaconda distribution is recommended, since it bundles these libraries along with Jupyter in a single installation.

## Data

Due to contractual restrictions with AZ Direct GmbH, the raw datasets cannot be redistributed or used outside the context of the original Udacity course materials. Only code, documentation, and derived outputs (such as summaries and charts) are shared.

## Results

From the clustering analysis, **Cluster 9** appears **overrepresented** among existing customers relative to the general population, indicating a segment that responds well to the company’s offerings. This cluster is characterized by:

- A higher proportion of individuals older than 60 years (elevated mean for `ALTERSKATEGORIE_GROB`, approximately 3.61).  
- A greater share of women (`ANREDE_KZ` mean around 1.54).  
- Individuals who are socially minded with **average** affinity on the corresponding personality scale (`SEMIO_SOZ` mean near 3.92).

In contrast, **Cluster 8** is **underrepresented** in the customer data when compared with the broader population, suggesting a segment that is less engaged with the company’s products. Typical traits in this cluster include:

- Fewer people in the 30–45 age bracket (`ALTERSKATEGORIE_GROB` mean about 1.81).  
- A relatively high proportion of women (`ANREDE_KZ` mean near 1.98).  
- Socially minded individuals with **high** affinity on the relevant personality dimension (`SEMIO_SOZ` mean around 3.23).

**Note:** The full workflow, including code and visual output, is documented in a single Jupyter Notebook, from which an accompanying HTML report is generated for easier viewing and sharing.

Sources
[1] Screenshot-2026-01-08-at-11.27.35-PM.jpeg https://ppl-ai-file-upload.s3.amazonaws.com/web/direct-files/attachments/images/54887223/24caa411-f504-46ae-b198-42e645a63835/Screenshot-2026-01-08-at-11.27.35-PM.jpeg
