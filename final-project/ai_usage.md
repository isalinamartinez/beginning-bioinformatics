
# AI Usage Documentation

## AI Tool Used

- ChatGPT (OpenAI)

## How AI Was Used

I used ChatGPT throughout this project to help with project planning, understanding the dataset, developing and troubleshooting code, breaking down concepts, interpreting results, creating figures, and organizing my report.

## Project Planning and Dataset Selection

I used ChatGPT to brainstorm an alternative project when I experienced delays in obtaining genotyping results for my original zebrafish growth-delay study.

When exploring available datasets, I considered how the data could relate to my original project and my current undergraduate research involving hspg2 and the extracellular matrix. I wanted my alternative project to remain relevant to what I was studying in the lab.

I made connections between the biological information available in the dataset and my initial research interests. These connections helped me decide on the research question, developmental stage, gene of interest, and overall focus of the analysis.

## Code Development and Troubleshooting

ChatGPT assisted with generating, explaining, and modifying code for:

- Loading and exploring the Daniocell dataset.
- Filtering cells at 5 dpf.
- Identifying the hspg2 gene in the expression matrix.
- Extracting raw counts using gzip and awk.
- Matching expression counts to their corresponding cell IDs.
- Calculating detectable expression percentages.
- Calculating total counts per cell.
- Normalizing expression using CP10K.
- Creating figures and summary tables.
- Saving and organizing the analysis outputs.

Not all suggested approaches worked. For example, the initial Python approach for extracting hspg2 counts was taking too long. I worked through alternative methods with ChatGPT and eventually used gzip and awk to extract the counts without loading the entire expression matrix into memory.

I also encountered issues with the Colab runtime, file management, and exporting results. ChatGPT helped me troubleshoot these issues and understand why certain approaches did not work.

## Conceptual Understanding and Application of Coursework

I also used ChatGPT as a learning resource throughout this project. When I encountered unfamiliar concepts or methods, I asked for explanations and breakdowns to better understand what I was doing and why.

Some of the concepts I worked through included:

- Sparse matrices and how expression counts are stored.
- Differences between one-based and zero-based indexing.
- Common identifiers and matching information between datasets.
- Raw expression counts and detectable expression.
- Absolute cell counts compared to percentages.
- UMI counts and their role in normalization.
- Counts per 10,000 (CP10K).
- Interpretation of zero expression counts.
- Computational efficiency when working with large datasets.
- Differences between exploratory analysis and statistical significance testing.

Throughout the analysis, I also made connections to concepts I learned in Biostatistics and Beginning Bioinformatics.

From Biostatistics, I revisited descriptive statistics, means, medians, percentages, distributions, sample sizes, and the limitations of comparing groups with unequal numbers of observations.

From Beginning Bioinformatics, I made connections to working with common identifiers, matching information between datasets, filtering data, transcriptomics, single-cell RNA-seq, and normalization.

I used ChatGPT to help me work through these concepts and connect what I had previously learned to the analysis I was performing. Rather than only focusing on obtaining results, I wanted to understand what the results represented and why certain methods were being used.

## Data Analysis and Interpretation

ChatGPT helped me understand the differences between raw counts, detectable expression percentages, and normalized expression.

I considered what each measurement could tell me about hspg2 expression across tissue populations. For example, mesenchyme had the highest number of cells with detectable expression, while muscle had the highest percentage of cells with detectable expression. After normalization, mural tissue had the highest mean normalized expression.

I also considered how differences in tissue population sizes and limitations in detecting gene expression could affect the interpretation of my results.

I made connections between these findings and my current research involving hspg2 in zebrafish while recognizing the limitations of this exploratory analysis.

## Visualization and Writing

ChatGPT assisted with generating and modifying code for figures and summary tables. However, I made the final decisions about which results needed a visual aid, whether a graph or table would be more appropriate, and how the information should be presented.

I also made decisions regarding the organization, colors, labels, and overall readability of the figures.

I used ChatGPT to help organize, revise, and condense sections of my report while maintaining my writing style. ChatGPT also assisted with preparing the README.md and this AI usage documentation.

## Examples of Questions and Requests

The following are examples of questions and concepts I discussed with ChatGPT throughout the project. These have been paraphrased for clarity.

- What is metadata? Does it refer to a large collection of data?
- Is matching cell IDs between the metadata and expression counts similar to getting a hit?
- How can a common identifier be used to combine information from two datasets?
- Why was the original Python method for extracting hspg2 counts taking so long?
- Why did we change our approach to extracting counts using gzip and awk?
- Why can the tissue with the highest number of expressing cells differ from the tissue with the highest percentage?
- How do differences in sample sizes affect comparisons between tissue populations?
- What is the difference between raw counts and normalized expression?
- Why are total UMI counts used for normalization?
- How can I verify that the calculated total counts match the nUMI values?
- What does a zero count mean biologically?
- Ask me questions about the extraction process again to check my understanding.


## Verification of AI-Assisted Work

I ran the code in Google Colab, reviewed the outputs, and made corrections when necessary.

Some of the verification steps included:

- Checking for duplicate cell IDs and indices.
- Confirming that cell IDs matched between the metadata and expression matrix.
- Confirming the total number of cells at 5 dpf.
- Verifying calculated total counts against the nUMI values for all 21,087 cells.
- Reviewing raw and normalized expression values.
- Comparing figure and table values with the notebook outputs.
- Correcting the rounding of mean raw counts in the exported summary table.
- Checking that the results reported in my paper matched the analysis.

## Final Responsibility

Although I used ChatGPT throughout this project, I made the final decisions regarding the research focus, what information to analyze, which results to present, and how to present them.

I also made connections to my previous coursework in Biostatistics, concepts learned in Beginning Bioinformatics, and my current undergraduate research.

This project allowed me to apply what I had learned in my courses to a biological question that was relevant to my research interests while also learning new computational methods.

I was responsible for running the analysis, reviewing the outputs, making corrections, and preparing the final submission. The numerical results reported in this project were obtained from the analysis of the publicly available Daniocell dataset in Google Colab.
