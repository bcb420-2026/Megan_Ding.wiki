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

(((("high throughput sequencing"[Platform Technology Type]) AND "mdd"[Description]) AND ("2021"[Publication Date] : "3000"[Publication Date])) AND "rna"[Description]) AND "homo sapiens"[Organism] 