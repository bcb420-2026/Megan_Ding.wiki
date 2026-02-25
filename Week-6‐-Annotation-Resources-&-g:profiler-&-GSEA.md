# 1. Annotation sources- GWAS catalog
## Objective
Answer key questions about GWAS catalog.
## Duration 
Feb. 22, 2026- 1 hr
## Process
 1. What sort of data is it? What sort of information does it offer us?

[GWAS catalog](https://www.ebi.ac.uk/gwas/home) is a database that contains summary statistics and raw results from genome wide association studies (GWASs) for >7 000 publications for >15 000 traits. It provides exploratory information about the statistical significance, direction, and strength of SNP-phenotype associations (and thereby indirect gene-phenotype associations as SNPs can be mapped to genes in various ways).

 2. When and where was it published? Was it published?

It was [first published](https://pubmed.ncbi.nlm.nih.gov/24316577/) Dec. 13, 2013 in Nucleic Acids Research. There is also a [follow up paper](https://pubmed.ncbi.nlm.nih.gov/39530240/) from Nov. 12, 2024.

 3. Is this annotation set updated regularly or is it a static source?

GWAS catalog adds new curated data approximately every two weeks!

 4. Where can I find this data? (link to the download web address or ftp site or publication where it can be found)

From the [main download page](https://www.ebi.ac.uk/gwas/downloads), you may find various versions of the database, such as a [bare bones one](https://www.ebi.ac.uk/gwas/api/search/downloads/associations/v1.0?split=false) and [one that contains additional annotations](https://www.ebi.ac.uk/gwas/api/search/downloads/associations/v1.0.2?split=false). They also have an [ftp server](https://ftp.ebi.ac.uk/pub/databases/gwas/releases/latest/).

 5. How is the data formatted and released? Does it exist in some sort of standard file format?

The most recent data are available as a tsv file with headers: 

DATE ADDED TO CATALOG* +: Date a study is published in the catalog

PUBMEDID* +: PubMed identification number

FIRST AUTHOR* +: Last name and initials of first author

DATE* +: Publication date (online (epub) date if available)

JOURNAL* +: Abbreviated journal name

LINK* +: PubMed URL

STUDY* +: Title of paper

DISEASE/TRAIT* +: Disease or trait examined in study

INITIAL SAMPLE DESCRIPTION* +: Sample size and ancestry description for stage 1 of GWAS (summing across multiple Stage 1 populations, if applicable)

REPLICATION SAMPLE DESCRIPTION* +: Sample size and ancestry description for subsequent replication(s) (summing across multiple populations, if applicable)

REGION*: Cytogenetic region associated with rs number

CHR_ID*: Chromosome number associated with rs number

CHR_POS*: Chromosomal position associated with rs number

REPORTED GENE(S)*: Gene(s) reported by author

MAPPED GENE(S)*: Gene(s) mapped to the strongest SNP. If the SNP is located within a gene, that gene is listed. If the SNP is located within multiple genes, these genes are listed separated by commas. If the SNP is intergenic, the upstream and downstream genes are listed, separated by a hyphen.

UPSTREAM_GENE_ID*: Entrez Gene ID for nearest upstream gene to rs number, if not within gene

DOWNSTREAM_GENE_ID*: Entrez Gene ID for nearest downstream gene to rs number, if not within gene

SNP_GENE_IDS*: Entrez Gene ID, if rs number within gene; multiple genes denotes overlapping transcripts

UPSTREAM_GENE_DISTANCE*: distance in bp for nearest upstream gene to rs number, if not within gene

DOWNSTREAM_GENE_DISTANCE*: distance in bp for nearest downstream gene to rs number, if not within gene

STRONGEST SNP-RISK ALLELE*: SNP(s) most strongly associated with trait + risk allele (? for unknown risk allele). May also refer to a haplotype.

SNPS*: Strongest SNP; if a haplotype it may include more than one rs number (multiple SNPs comprising the haplotype)

MERGED*: denotes whether the SNP has been merged into a subsequent rs record (0 = no; 1 = yes;)

SNP_ID_CURRENT*: current rs number (will differ from strongest SNP when merged = 1)

CONTEXT*: provides information on a variant’s predicted most severe functional effect from Ensembl

INTERGENIC*: denotes whether SNP is in intergenic region (0 = no; 1 = yes)

RISK ALLELE FREQUENCY*: Reported risk/effect allele frequency associated with strongest SNP in controls (if not available among all controls, among the control group with the largest sample size). If the associated locus is a haplotype the haplotype frequency will be extracted.

P-VALUE*: Reported p-value for strongest SNP risk allele (linked to dbGaP Association Browser). Note that p-values are rounded to 1 significant digit (for example, a published p-value of 4.8 x 10-7 is rounded to 5 x 10-7).

PVALUE_MLOG*: -log(p-value)

P-VALUE (TEXT)*: Information describing context of p-value (e.g. females, smokers).

OR or BETA*: Reported odds ratio or beta-coefficient associated with strongest SNP risk allele. Note that prior to 2021, any OR <1 was inverted, along with the reported allele, so that all ORs included in the Catalog were >1. This is no longer done, meaning that associations added after 2021 may have OR <1. Appropriate unit and increase/decrease are included for beta coefficients.

95% CI (TEXT)*: Reported 95% confidence interval associated with strongest SNP risk allele, along with unit in the case of beta-coefficients. If 95% CIs are not published, we estimate these using the standard error, where available.

PLATFORM (SNPS PASSING QC)*: Genotyping platform manufacturer used in Stage 1; also includes notation of pooled DNA study design or imputation of SNPs, where applicable

CNV*: Study of copy number variation (yes/no)

ASSOCIATION COUNT+: Number of associations identified for this study

It is also available as an [OWL knowledge base](https://ftp.ebi.ac.uk/pub/databases/gwas/releases/2025/01/31/gwas-kb.owl) that can be loaded into an RDF triple store, but this is only up to date as of Jan. 30, 2025. Working with the OWL file also requires a copy of the [schema ontology](https://ftp.ebi.ac.uk/pub/databases/gwas/releases/2025/01/31/gwas-diagram.owl) and of the [Experimental Factor Ontology (EFO)](http://www.ebi.ac.uk/efo/efo.owl).

 6. What identifiers are associated with these annotations?

The gene identifiers used are Entrez Gene IDs.

## Conclusions
- GWAS Catalog seems like a well maintained, accessible resource
- I wish they had fewer versions of the database, but I understand that granularity is important when dealing with researchers

## Outlook
- GWAS Catalog is probably not my first choice for GSEA type analyses as all of these SNP-phenotype associations are statistical and SNP to gene mapping does not always accurately capture why a SNP is significantly associated with a trait
- But if I'm struggling to get any significant enrichments using the GO, I may turn to the GWAS Catalog as some form of validation for my results

# 2. g:profiler Example
## Objective
Run g:profiler directly via website and from R on the example gene list.

## Duration 
Feb. 24, 2026- 30 min
## Process
### 2.1 Web interface
- go to [this website](https://biit.cs.ut.ee/gprofiler/gost), and paste in the gene list
- Data sources: Reactome, Go biologoical process, and Wiki pathways
- Multiple hypothesis testing: Benjamini hochberg
- there are options for different organisms, multiqueries, ordered lists
- should note version (e113_eg59_p19_6be52918 for this query) as these pathway ontologies get updated and results may not be consistent across versions

1. What is the top term returned in each data source?

GO:BP, immune system process, $p_{adj}$ = 6.417e-149

REAC, immune system, $p_{adj}$ = 1.926e-75

WP, TYROBP causal network in microglia, $p_{adj}$ = 1.259e-21 

2. How many genes are in each of the above genesets returned? (hint, in the Detailed results tab of g:profiler results if you click on the arrows next to the stats heading you will be able to see the number of genes in a term, number of genes in your query and number of genes in your query that are also in your term)

GO:BP, immune system process, T = 2871, Q = 424, T $\cap$ Q = 291

REAC, immune system, T = 2085, Q = 335, T $\cap$ Q = 217

WP, TYROBP causal network in microglia, T = 60, Q = 301, T $\cap$ Q = 27

3. How many genes from our query are found in the above genesets?

See T $\cap$ Q from 2.

4. Change g:profiler settings so that you limit the size of the returned genesets. Make sure the returned genesets are between 5 and 200 genes in size. Did that change the results?

Top hits per dataset:

GO:BP, antigen processing and presentation, $p_{adj}$ = 1.087e-39

REAC, Immunoregulatory interactions between a Lymphoid and a non-Lymphoid cell, $p_{adj}$ = 1.046e-27

WP, TYROBP causal network in microglia, $p_{adj}$ = 1.259e-21 

This gets us results that are more specific.

5. Which of the 4 ovarian cancer expression subtypes do you think this list represents?

Immunoreactive, due to enrichment of immune related terms.

6. Bonus: The top gene returned for this comparison is TFEC (ensembl gene id:ENSG00000105967). Is it found annotated in any of the pathways returned by g:profiler for our query? What terms is it associated with it g:profiler?

TFEC is associated with significant GO:BP terms: response to stimulus, response to stress, cellular response to stimulus, positive regulation of biological process, and more.

### 2.2 R interface
- use code (where query is a character vector of genes):
```
enres <- gost(
  query,
  organism = "hsapiens",
  ordered_query = FALSE,
  multi_query = FALSE,
  significant = TRUE,
  exclude_iea = FALSE,
  measure_underrepresentation = FALSE,
  evcodes = TRUE,
  user_threshold = 0.05,
  correction_method = "fdr",
  domain_scope = "annotated",
  custom_bg = NULL,
  numeric_ns = "",
  sources = c("GO:BP", "REAC", "WP"),
  as_short_link = FALSE,
  highlight = FALSE
)
```
- need ```evcodes = TRUE``` to get gene compositions of terms
- ```enres[["result"]][["intersection"]]``` will give us the genes in our query that are in each term produced

- better option to answer Q6, we programmatically get TFEC containing terms:

[1] "GO:BP, response to stimulus, 6.12782646022561e-71"    
                                 
 [2] "GO:BP, response to stress, 1.86419387894313e-55"    
                                   
 [3] "GO:BP, cellular response to stimulus, 4.48993464573663e-39"  
                          
 [4] "GO:BP, positive regulation of biological process, 1.27786850751509e-35"   
             
 [5] "GO:BP, positive regulation of cellular process, 5.16722973961269e-27"  
                
 [6] "GO:BP, biological regulation, 3.29916667230349e-26"             
                       
 [7] "GO:BP, regulation of biological process, 6.08192971250024e-25"  
                       
 [8] "GO:BP, regulation of cellular process, 9.99672888368501e-23"   
                        
 [9] "GO:BP, positive regulation of biosynthetic process, 8.01465705544941e-17"   
           
[10] "GO:BP, positive regulation of macromolecule biosynthetic process, 8.46135153285706e-17"

[11] "GO:BP, positive regulation of metabolic process, 4.56476914868274e-12"           
      
[12] "GO:BP, positive regulation of macromolecule metabolic process, 1.04825246523571e-11" 
  
[13] "GO:BP, negative regulation of biological process, 2.66558759350415e-10"       
         
[14] "GO:BP, negative regulation of cellular process, 1.47007687360752e-08"   
               
[15] "GO:BP, regulation of gene expression, 2.08330782694226e-06"   
                         
[16] "GO:BP, regulation of biosynthetic process, 3.58463427950561e-06"   
                    
[17] "GO:BP, regulation of macromolecule biosynthetic process, 4.22610283129812e-06"      
   
[18] "GO:BP, regulation of metabolic process, 5.02558765516673e-05"           
               
[19] "GO:BP, regulation of macromolecule metabolic process, 0.000133958609062206"   
         
[20] "GO:BP, negative regulation of metabolic process, 0.0083071223766419"   
                
[21] "GO:BP, negative regulation of biosynthetic process, 0.0252646996440208"  
              
[22] "GO:BP, negative regulation of macromolecule biosynthetic process, 0.0398180387551562"

## Conclusions
- web and R interfaces are very user friendly

## Outlook
- I don't really like the gostplot output -> looking to next week, Cytoscape!

# 3. GSEA Example
## Objective
Run GSEA from R on the example ranked gene list using fgsea and clusterProfiler.

## Duration 
Feb. 24, 2026- 30 min
## Process
Explain the reasons for using each of the following parameters:
mesenchymal vs immuno rank file: Full transcriptome, ranked gene file, our query of interest

genesets from the [baderlab genesetLinks to an external site.](http://download.baderlab.org/EM_Genesets/) collection from September 1, 2025 containing GO biological process, no IEA and pathways: important to have a fixed pathway reference to make analyses reproducible

maximum geneset size of 200- gene sets with too many genes are too non-specific

minimum geneset size of 15- gene sets that are too small may be obscure and not exactly relevant

gene set permutation 1000- for reproducibility

### 3.1 fgsea
What is the top gene set returned for the Mesenchymal sub type? 

HALLMARK_EPITHELIAL_MESENCHYMAL_TRANSITION, p-value = 0.001137656, $p_{adj}$ = 0.01649762, ES = 0.8628351, NES = 2.570253, n leading edge = 85, top gene = FBN1

What is the top gene set returned for the Immunoreactive subtype? 

HALLMARK_INTERFERON_ALPHA_RESPONSE, p-value = 0.004672897, $p_{adj}$ = 0.02531368, ES = -0.8528943, NES = -2.929697, n leading edge = 59, top gene = GBP4

### 3.2 clusterProfiler::GSEA
What is the top gene set returned for the Mesenchymal sub type? 

HALLMARK_EPITHELIAL_MESENCHYMAL_TRANSITION, p-value = 1.000000e-10, $p_{adj}$ = 6.190495e-09, ES = 0.8628351, NES = 2.572960, n leading edge = 85, top gene = FBN1

What is the top gene set returned for the Immunoreactive subtype? 

HALLMARK_INTERFERON_ALPHA_RESPONSE, p-value = 1.000000e-10, $p_{adj}$ = 6.190495e-09, ES = -0.8528943, NES = -2.872972, n leading edge = 59, top gene = GBP4 -> caveat: fgsea reverses the leading_edge list for terms with a negative ES, but clusterProfiler does not, so you need to reverse the terms in the core_enrichment column from the result field of the gseaResult object from clusterProfiler::GSEA to get the top underrepresented gene from a ranked list

## Conclusions
- fgsea seems to have more precise/accurate p-values compared to clusterProfiler::GSEA
- both packages have similar ES and NES values
- clusterProfiler::GSEA returns a huge object that includes the enrichment results and the provided background term data, which feels redundant but could be useful for reproducibility as you just need to provide one gseaResult object to show your results and parameters
- I like fgsea over clusterProfiler for GSEA, but clusterProfiler seems to have more functionality and be easier to use straight from the box (has gseGO, gseKEGG, gseWP, etc. so you don't have to download a background term set, but it is better practice to have a fixed, known background term set; has more interpretable, easier to use associated plots)
## Outlook
- I will probably use fgsea in A2 (I don't really want to touch the java app), so I'll have to rough it with the plots