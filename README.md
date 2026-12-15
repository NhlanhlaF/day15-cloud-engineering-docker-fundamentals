# Docker Fundamentals
# Overview 
Modern cloud applications are no longer deployed exclusively using traditional virtual machines. Organisations
increasingly use containers to package, distribute and run applications consistently across different computing
environments.
# Mission
Deploy a simple Nginx web server in a Docker container, access it from your browser, inspect its
status and logs, then stop and remove the container safely.
# Tools required 
• Docker must be installed and the Docker engine must be running. Docker Desktop users should wait until Docker Desktop
reports that it has started.
• You need a terminal: Terminal on macOS/Linux, or PowerShell/Windows Terminal on Windows.
• You need internet access to download the Nginx image.
• This lab uses host port 8080. If that port is already in use, use the alternative port.
# Architecture flow
Developer -> Docker Image -> Container Registry -> Docker Host -> Running Container
# Docker Environment
- docker --version
![Docker version](./screenshots/01-Docker-Version.png)
- docker info
![Docker information](./screenshots/02-Docker-Info-[1].png)
![Docker information](./screenshots/02-Docker-Info-[2].png)
- sudo system systemctl status docker 
![Docker information](./screenshots/02-Docker-Info-[2].png)
- sudo systemctl start docker 
![Docker information](./screenshots/02-Docker-Info-[2].png)
docker ps 
![Docker information](./screenshots/02-Docker-Info-[2].png)
# Download and manage docker images 
- docke pull nginx:alpine 
![Docker version](./screenshots/03-Download-Nginx.png)
- docker images
![Docker version](./screenshots/04-docker-images.png)
- docker image inspect nginx:alpine
![Inspect image](./screenshots/05-Docker-Image_Inspect_Nginx.png)
![Inspect Docker Image](./screenshots/05-Docker-Image_Inspect_Nginx[2].png)
- docker search nginx 
![Search Docker Hub](./screenshots/06-Search-Docker-Hub.png)
# Deploy Your First Web Server
- docker run -d \
--name mzuca-production-web \
-p 8081:80 \
nginx:alpine
![Create Container](./screenshots/07-Create-A-Container.png)
- docker ps 
![Verify container](./screenshots/08-Verify-Container.png)
- curl http://localhost:8081
![Test Web Server](./screenshots/09-Test-Web-Server.png)
- docker inspect mzuca-productiobn-web
![Inspect Container](./screenshots/10-Inspect-A-Container[1].png)
![Inspecting Container](./screenshots/10-Inspect-A-Container[2].png)
![Inspecting A Container](./screenshots/10-Inspect-A-Container[3].png)
![Inspecting Container](./screenshots/10-Inspect-A-Container[4].png)
![Inspecting Container](./screenshots/10-Inspect-A-Container[5].png)
![Inspecting Container](./screenshots/10-Inspect-A-Container[6].png)
- docker logs mzuca-production-web
![Inspecting logs](./screenshots/11-Inspect-Logs.png)
- docker logs -f mzuca-production-web
![Inspect Logs](./screenshots/12-Inspecting-Logs.png)
- docker ps 
![Verifying Container](./screenshots/13-Verify-Container.png)
- docker ps -a 
![Checking](./screenshots/14-Continue-To-Verify.png)
# Start a Web Server
- docker start mzuca-production-web
![Start a web server](./screenshots/15-Start-Webserver.png)
- docker ps 
![Check web](./screenshots/16-Verify_Web_Server.png)
- http://localhost:8081
![Access Web Page](./screenshots/17-Acccess-web-server-=Page.png)
# Stop and Restart the Web
- docker stop mzuca-production-web
- docker ps 
- docker ps -a 
![Stopping Web](./screenshots/18-Stop-And-Start.png)
- docker restart mzuca-production-web
- docker ps
![Restart Web Server](./screenshots/19-Restart-Web-Server.png)
# Clean up 
- docker stop mzuca-production-web
- docker rm mzuca-production-web
- docker ps -a 
![Stop and remove Container](./screenshots/20-Remove-Container.png)

