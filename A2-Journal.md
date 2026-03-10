## Objective
Do ORAs from DEA results from A1.

## Duration 
Mar. 3 to 10, 2026- 10 hrs

## Process

### A1 review

- we have a decent number of DE genes, but the heatmap doesn't show much consistency within MDD vs. controls and differences between groups, even when strat by sex
- nervous to see if we get any significant enrichments...

### g:profiler & fgsea

- not much troubleshooting here, see week 6's journal entry

Enrichment profiles look decent:
<img width="864" height="533" alt="image" src="https://github.com/user-attachments/assets/4bb46180-8ade-4a04-b905-d7bf3665500c" />

<img width="864" height="533" alt="image" src="https://github.com/user-attachments/assets/c5b205a2-7592-4933-8068-afc2f19b08bf" />

<img width="864" height="533" alt="image" src="https://github.com/user-attachments/assets/6a5769f7-f0b3-4206-a061-30948c826711" />

- but nothing is significant at FDR = 0.05, or 0.1, or 0.2 ...

<img width="1010" height="646" alt="image" src="https://github.com/user-attachments/assets/cfd67339-fc45-424b-9bbb-5eeab311882c" />

### Cytoscape

- took FDR < 0.6 for fgsea enrichments 
- AAAAAAGGHHGHHHGGG... frustrating
- did some RCy3'ing but I devolved to fiddling with the GUI to get nice colours, layouts, and a legend
- a lot of singletons, probably due to my extremely relaxed FDR threshold
- not really a clear pattern in summary network
<img width="589" height="380" alt="summary_network1" src="https://github.com/user-attachments/assets/896769db-16a7-4ee3-8ce9-82c5f7f90a92" />

- how do I make the images less pixely????: I can change the image size

### Lit Comparison
- I'm finding a lot of non-sex specific literature results
- My results generally align with the lit, but I have to dig and strech 

### Compiling

works!
```
docker run --rm -it -v C:/Users/mding/Desktop/BCB420/Megan_Ding:/home/rstudio/projects --user rstudio risserlin/bcb420-base-image:winter2026 /usr/local/bin/R -e "rmarkdown::render('/home/rstudio/projects/A2_MeganDing.Rmd',output_file='/home/rstudio/projects/A2_MeganDing.html')" > A2_MeganDing_out.html

```
## Conclusions
- some interesting terms relating to protein degradation, general inflammation, and catabolic processes
- the general inflammation and the transcription related terms align with my current research into the genetic component of the transcriptomic patterns in MDD in youth specifically

## Outlook
- I understand why the original paper took a multi-omic approach because using just bulk mRNA-seq does not provide a clear signal
