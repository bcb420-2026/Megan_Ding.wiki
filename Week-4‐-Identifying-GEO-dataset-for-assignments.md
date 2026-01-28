# 4.0 A1 tutorial notes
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

# 4.1 Gene ID mapping
## Objective
Complete exercises 1-3 from the id mapping in-class workbook.

## Duration 
Jan. 27, 2026- 30 min

## Process
### ENSG ID to HGNC symbol
- need: version stripped ENSG IDs, biomart object
- produces: data.frame with ensembl_gene_id and hgnc_symbol column
```
ensembl <- useMart("ensembl", dataset = "hsapiens_gene_ensembl")

map <- getBM(
    attributes = c("ensembl_gene_id", "hgnc_symbol"),
    filters = "ensembl_gene_id",
    values = ensembl_ids,
    mart = ensembl
)
```
### In general
- see all attributes in mart:
```
 listAttributes(mart, page, what = c("name", "description", "page"))
```
- specify page = "feature_page" to get attributes that map to genes

- there are a lot of attributes, so we can use regex patterns to narrow them down 
```
searchAttributes(mart, pattern)
```

- we can use any attribute from listAttributes in filters (as long as we supply them in values) and attributes when querying a mart

## Conclusions
- Biomart can be finicky
- Some ENSG IDs can map to multiple HGNC symbols, some ENSG IDs don't map to any HGNC symbols (indirect way of seeing if ENSG ID is a gene or some other non-coding region)


## Outlook
- Useful tool
- Use for making more human-readable figures
- Comparing differently formatted gene lists

# 4.2 Identifying interesting GEO entries
## Objective

## Duration 

## Process


## Conclusions


## Outlook
