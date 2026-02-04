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



### 
## Conclusions
- Biomart can be finicky
- Some ENSG IDs can map to multiple HGNC symbols, some ENSG IDs don't map to any HGNC symbols (indirect way of seeing if ENSG ID is a gene or some other non-coding region)


## Outlook
- Useful tool
- Use for making more human-readable figures
- Comparing differently formatted gene lists

# 5.2 Differential Expression Analysis
## Objective
Go through the limma-voom, edgeR, and DESeq2 tutotials from the differential expression in-class exercise.

## Duration 
Feb. 3, 2026- 1.5 hr

## Process
### limma-voom

### edgeR


### DESeq2

## Conclusions
- Biomart can be finicky
- Some ENSG IDs can map to multiple HGNC symbols, some ENSG IDs don't map to any HGNC symbols (indirect way of seeing if ENSG ID is a gene or some other non-coding region)


## Outlook
- Useful tool
- Use for making more human-readable figures
- Comparing differently formatted gene lists

