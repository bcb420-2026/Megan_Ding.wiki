## Objective
Install Docker and Setup BCB420 Course Image
## Duration 
15 min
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
Run Docker image:

	docker run -e PASSWORD=changeit  -v C:/Users/mding:/home/rstudio/projects -p 8787:8787 risserlin/bcb420-base-image:winter2026
- Cannot use “$(pwd)” because my stupid Windows OS uses \ instead of / in path names

Access RStudio server:
- Open web browser and go to http://localhost:8787/
- Login with username *rstudio*, password *changeit*


## Conclusions

- I can now use Docker

## Outlook
- I should probably use Docker to develop any R code that I want to be reproducible