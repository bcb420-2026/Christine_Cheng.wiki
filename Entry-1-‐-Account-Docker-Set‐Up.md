### January 9, 2026
* successfully downloaded docker
* successfully pulled the Dockerfile image
* had difficulties creating the container with appropriate host port and host directory
  * Docker was automatically generating random host ports and everytime I started up the container, I would have to access a different `localhost:<port number>` > set to `localhost:8181` by specifying argument: `-p 8787:8787`
  * `-v "$(pwd)":/home/rstudio/projects` resulted in `docker: invalid reference format` error message > had to write with Windows file path formatting: `-v C:\Users\chris\Downloads\BCB420H1-S:/home/rstudio/projects`
  * final working command: `docker run -e PASSWORD=changeit -v C:\Users\chris\Downloads\BCB420H1-S:/home/rstudio/projects -p 8787:8787 risserlin/bcb420-base-image:winter2026`
* successfully accessed Rstudio at `localhost:8181` using Username: `rstudio` and Password: changed
