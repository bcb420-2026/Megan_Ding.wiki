# 1.1 Setup
## Objective
Install Docker and setup BCB420 course image
## Duration 
Jan. 6, 2026- 15 min
## Process
### Install Docker Desktop
https://docs.docker.com/desktop/setup/install/windows-install/

	wsl --version  
- version appeared! Can use WSL as backend

Downloaded “Docker Desktop Installer.exe”, ran it, followed interactive installation, selected WSL 2 as backend in Configuration

Check installation:

	docker run hello-world  
- successful!


### Course image
Copy BCB420 Winter 2026 course image:
```
docker pull risserlin/bcb420-base-image:winter2026
```
Run Docker image (creates container):

	docker run -e PASSWORD=changeit  -v C:/Users/mding/Desktop/BCB420:/home/rstudio/projects -p 8787:8787 risserlin/bcb420-base-image:winter2026
- Cannot use “$(pwd)” because my stupid Windows OS uses \ instead of / in path names

Access RStudio server:
- Open web browser and go to http://localhost:8787/
- Login with username *rstudio*, password *changeit*


## Conclusions

- I can now use Docker
- I like that I can attach a local volume a virtual one

## Outlook
- I should probably use Docker to develop any R code that I want to be reproducible

# 1.2 Docker Exercise
## Objective
Add to course base image and do some R coding in a Docker container
## Duration
Jan. 8, 2025- 35 min
## Process
### Build on top of course base image
- image should be in a file called *Dockerfile*
- do not need to copy + paste all of the layers from the base image
- just need to add FROM risserlin/bcb420-base-image:winter2026 at the top
- use example Bioconductor package installation commands to install DESeq2 (already installed), pheatmap (already installed), and enrichplot
- that's it for the Dockerfile

Build image:
```
docker build -t bcb420_week1 . 
```
- names image to bcb420_week1
- automatically detects file named Dockerfile in current directory (.)

### Create container
Use similar command to previous journal entry:
```
docker run -e PASSWORD=changeit  -v C:/Users/mding/Desktop/BCB420:/home/rstudio/projects -p 8787:8787 bcb420_week1
```
### Use container to do simple differential expression analysis
- Open web browser and go to http://localhost:8787/
- Login with username *rstudio*, password *changeit*
- Generate gene expression matrix from neg. binomial distribution
- Don't center, just scale columns before calculating fold change
- Just bar plots to graph plain fold change and log2 fold change
## Conclusions
- I don't need to have a program (like GSEA) installed to use it from a Docker container, I just need a pre-built image that includes the program
- Building a Docker image can be very finicky

## Outlook
- I'm understanding Docker a bit more now, maybe I'll try to build a python-PyMC oriented image 
- Or maybe I'll just stick to building on top of the course base image
