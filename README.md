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

