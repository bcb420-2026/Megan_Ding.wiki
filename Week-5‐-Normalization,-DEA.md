# 5.1 Normalization
## Objective
Go through the worked example in the normalization in-class exercise.

## Duration 
Feb. 3, 2026- 1 hr

## Process
Key Steps:
### Understand raw count data
- use box plots per sample, can also plot density
- will be 0 inflated

### Raw counts to CPM
- can use edgeR::cpm --> rows are genes, columns are samples

### Filter out lowly expressed genes
- edgeR::filterByExpr(x_cpm, min.count = 3)
- tune min.count, maybe use mean-variance plots
- makes the box plots a lot less zero centered

- can incorporate a design matrix (indicator variables about each sample's case/control, cell type, sex, etc.) --> rows are samples, columns are features
- edgeR::filterByExpr(x_cpm, min.count = 3, design = design) --> produces logical vector about which gene expression rows to keep

### Normalization
1. Library-size scaling: divide each sample by its total counts (or reads) to account for sequencing depth.

CPM - divide by library size/1 000 000.
TPM - divide by gene length, then library size (prefered)
FPKM/RPKM - similiar but one uses reads and the other fragments. normalizes for gene length and library size at the same time.

2. Distribution-based normalization

e.g. quantile normalization to force sample distributions to match, common in microarrays.

3. RNA-seq composition-aware methods

3.1. edgeR: TMM
TMM looks at most genes, ignores the weird ones, figures out how different two samples really are, and uses that to scale the samples so they’re comparable.
- CPM after TMM normalization
```
library(edgeR)

dge <- DGEList(counts = counts)
dge <- calcNormFactors(dge, method = "TMM")
logcpm <- cpm(dge, log = TRUE, prior.count = 1)
```

3.2. DESeq2: size factors
RLE finds what “most genes” are doing compared to a typical sample. It adjusts each sample so that the median gene looks the same in all samples.

```
library(DESeq2)

dds <- DESeqDataSetFromMatrix(countData = counts, colData = meta, design = ~ condition)
dds <- estimateSizeFactors(dds)

norm_counts <- counts(dds, normalized = TRUE)
```

Overall, post-normalization of samples' box plots should have similar medians across samples and few/no points outside of the +- 1.5 IQR

## Conclusions
- nice that there are high level functions that do these complex normalization transformations for us

## Outlook
- I like TMM for my assignment dataset
- I wonder how different DEA results will be after CPM, TMM, RLE normalization

# 5.2 Differential Expression Analysis
## Objective
Go through the limma-voom, edgeR, and DESeq2 tutotials from the differential expression in-class exercise.

## Duration 
Feb. 3, 2026- 1.5 hr

## Process
- all processes start from filtered and normalized count data
### limma-voom
- made for microarrray data
Key steps:
```
v <- limma::voom(dge_f, design, plot = TRUE)
fit <- limma::lmFit(v, design)
fit <- limma::eBayes(fit, trend = TRUE)

# Contrasts
contr <- limma::makeContrasts(
  `3CTG_vs_NT` = treatment3CTG - treatmentNT,
  `20CTG_vs_NT` = treatment20CTG - treatmentNT,
  `20CTG_vs_3CTG` = treatment20CTG - treatment3CTG,
  levels = design
)

fit2 <- limma::contrasts.fit(fit, contr)
fit2 <- limma::eBayes(fit2, trend = TRUE)

res_3_vs_nt <- limma::topTable(fit2, coef = "3CTG_vs_NT", number = Inf, sort.by = "P")
res_20_vs_nt <- limma::topTable(fit2, coef = "20CTG_vs_NT", number = Inf, sort.by = "P")
res_20_vs_3 <- limma::topTable(fit2, coef = "20CTG_vs_3CTG", number = Inf, sort.by = "P")
```
- produces fewer significant DEGs than other methods

### edgeR
Key steps:

```
contr <- makeContrasts(
  `3CTG_vs_NT` = treatment3CTG - treatmentNT,
  `20CTG_vs_NT` = treatment20CTG - treatmentNT,
  `20CTG_vs_3CTG` = treatment20CTG - treatment3CTG,
  levels = design
)

# Estimate dispersion and fit QL model
edge <- edgeR::estimateDisp(dge_f, design)
fit <- edgeR::glmQLFit(edge, design)

qlf_3_vs_nt <- edgeR::glmQLFTest(fit, contrast = contr[, "3CTG_vs_NT"])

tab_3_vs_nt <- edgeR::topTags(qlf_3_vs_nt, n = Inf)$table %>% rownames_to_column("ensembl")
```

### DESeq2
Key steps:
```
dds <- DESeqDataSetFromMatrix(
  countData = count_mat,
  colData = as.data.frame(meta),
  design = ~ cellline + treatment
)

dds <- DESeq(dds)

res_20_vs_nt <- results(dds, contrast = c("treatment", "20CTG", "NT"))
res_3_vs_nt <- results(dds, contrast = c("treatment", "3CTG", "NT"))
res_20_vs_3 <- results(dds, contrast = c("treatment", "20CTG", "3CTG"))
```
- more highly significant genes than edgeR
- larger logFCs than edgeR too

## Conclusions
- most conservative: limma-voom, edgeR, DESeq2 :least conservative (at least for the data from GSE233947 in the example and after edgeR::filterByExpr and TMM normalization)

## Outlook
- I would like a pairwise spearman's correlation between the DEA results from these three methods
- I still like edgeR!
