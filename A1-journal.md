# 0. A1 tutorial notes (Jan. 27, 2026)
- READ RUBRIC!!!
- Use headers and steps from assignment page (need table of contents)
- Figures + tables should be publication quality, fig + table captions (description title, method, statistical inference, don't need to do interpretation in caption) + labels required
- Make sure notebook compiles with the course Docker 
```
docker run --rm -it -v "$(pwd)":/home/rstudio/projects --user rstudio risserlin/bcb420-base-image /usr/local/bin/R -e "rmarkdown::render('/home/rstudio/projects/name_of_rmd.Rmd',output_file='/home/rstudio/projects/name_of_html.html')" > processing_output_filename
```
- Include comments in code + understadable variable names
- Hide unnecessary code output (can add option to hide/show code blocks, code_folding: hide)
- Don't just copy + paste from lectures
- Collect all questions in bottom of report (in Discussion section) and answer them directly (can link question to section in report that answers it)
- Need logical flow + interpretation of figures (hypothesis)
- Include only relevant background info
- In-text references should link to citation/paper
- Make references.bib
- Journal entry must be updated as I work on the assignment (add link to journal entry in assignment submission)
- [RMarkdown examples](https://github.com/bcb420-2026/RMarkdown_Tutorial/blob/main/RMarkdown_cheatsheet.html) for report formatting

# 1. Identifying interesting GEO entries
## Objective
Find a GEO dataset to analyse for my assignments.

## Duration 
Jan 31, 2026- 30 min

## Process

### Query
- I decided to use the [NIH GDS web tool](https://www.ncbi.nlm.nih.gov/gds) instead of the GEOmetadb approach we learned last week since the database doesn't include any 2025 GEO accessions
- used query: (((("high throughput sequencing"[Platform Technology Type]) AND "mdd"[Description]) AND ("2021"[Publication Date] : "3000"[Publication Date])) AND "rna"[Description]) AND "homo sapiens"[Organism] 
- "high throughput sequencing"[Platform Technology Type] and "rna"[Description]) to limit to RNA-seq datasets
- "mdd"[Description] since I am interested in the transcriptomic presentations of major depressive disorder
- "2021"[Publication Date] : "3000"[Publication Date] to only include recent datasets published since 2021
- "homo sapiens"[Organism] since we are required to analyse a human-based dataset
- chose [GSE251778](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE251778), *Sex-specific and multiomic integration enhance accuracy of peripheral blood biomarkers of major depressive disorder [RNA-Seq]*, since I think the sex-specific approach is key for MDD research and blood based transcriptomics have strong theraputic applications

### Dataset description

|  | Total | Male | Female |
|---|---|---|---|
| n control | 89 | 34 | 55 |
| n case | 80 | 30 | 50 |

Associated study: [Using multiomic integration to improve blood biomarkers of major depressive disorder: a case-control study](https://pubmed.ncbi.nlm.nih.gov/39914267/)

- large numbers of features met genome-wide significance, with 2749 (1527 up, 1222 down) and 1775 (1159 up, 616 down) DEGs in females and males, respectively (FDR < 0.1)
- in females, GO enrichments involved hormone synthesis, such as thyroid/parathyroid, ovarian steroids, aldosterone (NES = 1.84, FDR = 0.03) and cortisol (NES = 1.84, FDR = 0.02), and the glutamatergic synapse (NES = 1.86, FDR = 0.04)
- in males, they were notably related to: immune responses, such as phagocytosis (NES = 2.14, FDR < 10−4), Toll-like receptor signalling (NES = 1.67, FDR = 1.8 × 10−2), leukocyte transendothelial migration, necroptosis (NES = 1.72, FDR = 1.19 × 10−2), IL-17 signalling pathway (NES = 1.76, FDR = 7.22 10−3); energy metabolism, including oxidative phosphorylation (NES = 1.81, FDR = 3.81 × 10−3) glycolysis (NES = 1.71, FDR = 1.37 × 10−2), pentose phosphate pathway (NES = 1.84, FDR = 2.96 × 10−3), carbon metabolism (NES = 1.82, FDR = 3.99 × 10−3); the proteasome (NES = 2.21, FDR < 10−4); mTOR signalling (NES = 1.56, FDR = 4.59 × 10−2); and the synaptic vesicle cycle (NES = 1.88, FDR = 1.61 × 10−3).

## Conclusions
- GSE251778 seems to be a dataset with all of the required characteristics, and an interesting premise

## Outlook
- the original paper took a multi-omic approach (mRNA, miRNA, DNAm), this may suggest that mRNA-seq alone may have limited predictive ability for MDD
- may be interesting to compare a sex stratified approach vs. an analysis that just includes sex as a covariate in DEA

# 2. Count Cleaning (not much to say) + DEA (frustrating)
## Objective
Clean raw counts from GSE251778 and do DEA.
## Duration 
Feb 8-10, 2026- 15 hr

## Process

### Workflow
- Not 100% vibing with the step order outlined on the assignment (why would I stress over ID mapping when I'll probably end up dropping 70% of the gene counts anyway?, why would I )
My plan:
1. Retrieve Data
2. Outliers
3. CPM filter
4. ID Mapping (compare before vs. after CPM filtering)
5. Normalize via TMM
6. Outliers again
7. DEA
8. Visualize DEA

### Study Note

From Mokhtari et al. (2025):
RIN (mRNA samples)	
| | F value | p-value |
|---|---|---|
| MDD status | 0.588 | 0.44 |
| Sex | 8.561 | 0.004 |

There is a significant difference in RNA integrity numbers between sexes... Will we see this in the DEA???


### Compare models
- tried both the QL and GLM fits
QL:
<img width="1182" height="730" alt="image" src="https://github.com/user-attachments/assets/a7163abf-6c04-40f3-9e11-db836d614967" />

GLM:
<img width="1182" height="730" alt="image" src="https://github.com/user-attachments/assets/5de0608f-1314-41fa-b34a-700f6bdf744e" />

- QL looks better???

GLM code:
```
glmfit_0_vs_1 <- edgeR::glmFit(edge, design)

volcano_plot_contr_glm <- function(ft = glmfit_0_vs_1, contrast = contr, 
                               contr_name = "MDDvctrl", 
                               plt_title = "MDD vs control"){
  glmtest_0_vs_1 <- edgeR::glmLRT(ft, contrast = contrast[, contr_name])
  
  tab <- topTags(glmtest_0_vs_1, n = Inf)$table %>%
  rownames_to_column("gene") %>%
  mutate(
    neglog10P = -log10(PValue),
    direction = case_when(
      FDR < 0.05 & logFC > 0 ~ "Up",
      FDR < 0.05 & logFC < 0 ~ "Down",
      TRUE ~ "Not sig"
    )
  )

ggplot(tab, aes(x = logFC, y = neglog10P)) +
  geom_point(aes(color = direction), alpha = 0.7, size = 1.2) +
  scale_color_manual(values = c(
    "Up" = "red",
    "Down" = "blue",
    "Not sig" = "grey70"
  )) +
  geom_vline(xintercept = c(-1, 1), linetype = "dashed", color = "steelblue") +
  geom_hline(yintercept = -log10(0.05), linetype = "dashed", color = "steelblue") +
  theme_minimal() +
  labs(
    title = plt_title,
    x = "log2 fold change (logFC)",
    y = "-log10(p-value)",
    color = NULL
  )
}


for(n in colnames(contr)){
  plot(volcano_plot_contr_glm(contr_name = n, 
                               plt_title = n))
}
```

### Sex stratification adventures
- expression heatmap is pretty much only picking up on sex differences
- edgeR::glmQLFit won't even fit on a design matrix with just an intercept, condition, and sex (it crashes my R session after running for 5 minutes) -> only fits when there's a sex:condition interaction term!

- I guess I should try to do the whole pipline stratified by sex ... sigh

- can't run RRHOComparison on 3 sets because it's taking > 20 minutes! -> would be interesting to see if one male's DE results are more similar to the unstratified results than the female's despite there being more females than males in the sample
```
stratsvmixed <- RRHOComparison(male_list, female_list, mixed_list)
```

### Compare to original paper's results
- to compare to the original paper I wanted to download their DEA results but this code downloads an unreadable file:

```
download_dir <- file.path(getwd())

# check if the file exists before downloading
if(!file.exists(file.path(download_dir, "mmc15.xlsx"))){
  download.file("https://pmc.ncbi.nlm.nih.gov/articles/instance/11848217/bin/mmc15.xlsx", file.path(download_dir, "mmc15.xlsx"), mode = "wb")
}
```
- I just included the excel file in my repo
- rrho not working!!!
```{r}
# https://pmc.ncbi.nlm.nih.gov/articles/instance/11848217/bin/mmc15.xlsx

# read in DEA results from original paper
mokhtari_female <- read_excel(file.path(download_dir, "mmc15.xlsx"), sheet = "mrna_female")
mokhtari_female_list <- as.data.frame(mokhtari_female[, c("GeneID", "log2FoldChange")])
colnames(mokhtari_female_list) <- c("ensembl_gene_id", "logFC")
mokhtari_male <- read_excel(file.path(download_dir, "mmc15.xlsx"), sheet = "mrna_male")
mokhtari_male_list <- as.data.frame(mokhtari_male[, c("GeneID", "log2FoldChange")])
colnames(mokhtari_male_list) <- c("ensembl_gene_id", "logFC")


# rrho compare to our results
mokhtari_malevmale <- RRHO(male_list, mokhtari_male_list, 
                           alternative = "two.sided", plots = TRUE, outputdir = paste0(file.path(getwd()), "/rrho_plots"), labels = c("male", "mokhtari_male"))
mokhtari_femalevfemale <- RRHO(female_list, mokhtari_female_list, 
                               alternative = "two.sided", plots = TRUE, outputdir = paste0(file.path(getwd()), "/rrho_plots"), labels = c("female", "mokhtari_female"))
# all 0s
mokhtari_malevmalep2 <- pvalRRHO(mokhtari_malevmale, replications = 30)
mokhtari_femalevfemalp2 <- pvalRRHO(mokhtari_femalevfemale, replications = 30)

mokhtari_malevmale <- RRHO(male_list, mokhtari_male_list, 
                           alternative = "enrichment")
mokhtari_femalevfemale <- RRHO(female_list, mokhtari_female_list, 
                               alternative = "enrichment")
# also all 0s
mokhtari_malevmalep1 <- pvalRRHO(mokhtari_malevmale, replications = 30)
mokhtari_femalevfemalp1 <- pvalRRHO(mokhtari_femalevfemale, replications = 30)
```
- only getting p-values of 0 for one sided and 2 sided tests
- interesting scatter plots though:
<img width="1200" height="1200" alt="image" src="https://github.com/user-attachments/assets/17e14730-972f-4067-81cd-fd09f27352b4" />
<img width="1200" height="1200" alt="image" src="https://github.com/user-attachments/assets/9ded6660-cad9-4ab1-9cc7-7d0cce31fce4" />
- seems like there's good agreement for the highest ranked genes and then poor agreement for higher ranked genes
- original paper used DESeq2 but I used edgeR
- I wonder if there are other considerations that account for these differences

### Compiling
works!
```
docker run --rm -it -v C:/Users/mding/Desktop/BCB420/Megan_Ding:/home/rstudio/projects --user rstudio risserlin/bcb420-base-image /usr/local/bin/R -e "rmarkdown::render('/home/rstudio/projects/A1_MeganDing.Rmd',output_file='/home/rstudio/projects/A1_MeganDing.html')" > A1_MeganDing_out.html
```

## Conclusions
- sex stratified analysis looks better than the whole sample analysis
- got quite a few up and down regulated genes in MDD vs. Control

## Outlook
- I should probably use only the male or female strata in later assignments
- I'm curious about ORA results now!