# biom5350-seq-tools
final project pipline code
# Airspace macrophage gene expression after bleomycin injury
This repository contains an R analysis of single-cell RNA sequencing data from mouse airspace macrophages. I asked whether four genes associated with macrophage reprogramming during early Kras-driven tumor development showed similar changes 14 days after bleomycin injury. My predictions were higher expression of Msr1, Cdh1, and Ch25h and lower expression of H2-Ab1.

# Display item of merit
GSE280003/results_GSE280003/volcano.png, which is the volcano plot.
Each point represents a gene. The horizontal axis is the log2 fold change for bleomycin relative to untreated controls. The dashed horizontal line marks a Benjamini–Hochberg adjusted P value of 0.05. Only MSR1 meets my prediction unfortunately. 

# Source Data
(https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE280003)  NCBI GE0: GSE280003
samples <- tribble(
  ~gsm,         ~condition,   ~prefix,
  "GSM8585418", "Untreated",  "Homeostasis_D00_AM_rep1",
  "GSM8585419", "Untreated",  "Homeostasis_D00_AM_rep2",
  "GSM8585420", "Untreated",  "Homeostasis_D00_AM_rep3",
  "GSM8585487", "Bleomycin",  "bleo_D14_AM_rep1",
  "GSM8585488", "Bleomycin",  "bleo_D14_AM_rep2",
  "GSM8585489", "Bleomycin",  "bleo_D14_AM_rep3"
)
Pulled data from three samples that were untreated and 3 samples(mouse) that were given 14 days under bleomycin. 

# Repository contents

(GSE280003/My pipeline analysis.ipynb](<GSE280003/My pipeline analysis.ipynb>) my code to generate output

(GSE280003/results_GSE280003/](GSE280003/results_GSE280003/) My outputs, the volcano plot, also the genome-wide results (all_genes.tsv.gz), and the four-marker results(four_markers.tsv)

(sample_qc.tsv](GSE280003/results_GSE280003/sample_qc.tsv) These are QC measurements for the sample, also record how much cells are retained

(input_checksums.tsv](GSE280003/results_GSE280003/input_checksums.tsv) MD5 checksums for the 6*3 files

(sessionInfo.txt](GSE280003/results_GSE280003/sessionInfo.txt) Records of R and package versions used

(GSE280003/conversation_log.pdf](GSE280003/conversation_log.pdf) My gruelling dialogue with Chatgpt

(GSE280003/conversation_log.pdf](GSE280003/implementation plan.md) My implementation of AI

# Run the analysis in cocalc
1.view terminal
2. run: git clone https://github.com/zhu17-cloud/biom5350-seq-tools.git  in terminal
3. open `biom5350-seq-tools/GSE280003/My pipeline analysis.ipynb`, set kernal to R
4. I used  R 4.5.2, Seurat 5.5.1, tidyverse 2.0.0, and DESeq2 1.50.2.


# Analysis Rationale
This is psuedobulk analysis. Basically use seurat to filter out cells with above 15 percent mitochondrial counts (basically followed what king et al. did here for QC) 
Cells had at 1000 total counts along with 500 genes. I then summed raw gene counts across the retained cells within each sample to produce six pseudobulk profiles.
Then I used Deseq2 to get cells of at least 10 counts. I used a two-sided Wald test(divides the estimated \(\log _{2}\) fold change by its standard error (lfcSE) to get a z-statistic, then computes a two-tailed p-value against a standard normal distribution). I had Benjamini–Hochberg adjustment to make sure adjusted p-values never decrease as raw p-values rise. Also false discovery rate was kept at 5 percent. 

# limitations
Didn't bother to seperate resident and migrated populations although they could have very distinctive phenotypes. Thinking back on this, not doing this was kind of a waste, because why bother to use scRNA seq data when I could have used bulk RNA. 



