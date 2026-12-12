 DOCKER
 
What is Docker?

Docker is an open-source platform used to build, package, and run applications inside containers.
“Docker allows developers to run applications with all their required dependencies in a consistent environment.”


Why do we use Docker?

Suppose you develop a Python application on your laptop.

It works perfectly on your laptop, but when you run it on another computer,

it shows errors because of different Python versions or missing libraries.
Docker solves this problem by packaging the application and its dependencies into a container.
Main benefit: It works consistently across different environments.
What is a Docker container?
A Docker container is a running instance of a Docker image. It is:
Lightweight (shares OS kernel)
Isolated (has its own filesystem, network, and process space)
Portable (can run on any system with Docker installed)

Concept
   Meaning
Docker Image
   Template used to create containers
Docker Container
   Running instance of an image 
Docker Engine
   Runs and manages containers
Dockerfile
   Instructions to build an image
Docker Hub
   Online registry for Docker images
Docker Volume
   Stores persistent data
Docker Network
   Allows containers to communicate
 
 
Command
    Purpose
docker --version
    Check Docker version
docker pull nginx
    Download Nginx image
docker images
    List available images
docker run nginx
    Create and run a container
docker ps
    Show running containers
docker ps -a
    Show all containers
docker stop CONTAINER_ID
    Stop a container
docker startCONTAINER_ID
    Start a stopped container
docker rm CONTAINER_ID
    Remove a container
docker rmi IMAGE_NAME
    Remove an image

Docker run -d -P nginx:latest       Create and run a container (Automatic port mapping )
docker run -d -p 8080:80 nginx:latest     Create and run a container (Manual port mapping )
Docker exec container_id sh ,   Docker exec container_id bash   → “Both commands are used to enter inside a running Docker container and execute commands from its terminal”. 
Docker top <container id>

 Difference between monolithic and microservice ?
Difference between traditional(baremetal) , virtualization and containerization deployment?
Introduction to containerization, container , image ?
Introduction to docker ?
Docker CE (community edition) vs docker EE (enterprise edition) ?
Containerization tools & types  ?

30/11/26
apt update
apt install docker.iow
docker login
docker pull charlesmuchogo/amazone
docker images
docker tag charlemuchogo/amazone:latest amazone:v1
docker tag charlesmuchogo/amazone:latest sahil060703/amazone:v1
docker images
docker push sahil060703/amazone:v1

V-06 
Docker ps – containers list (running)
Docker ps -a  - conatiners running + dead
Docker images –
Docker stop (c-id)
Docker rm ( c -id)
Docker rmi (img-id)
Docker ps -qa – running cont only id
 
Docker life cycle
-        Docker stop
-        Docker start
-        Docker run
-        Docker rm
-        Docker create + docker start = docker run – to create a container from img
-        Docker build dockerfile
 
-d – for detach
-p – manual port
-P – automatical port mapping
Exec – execute
-it – informative terminal
-        Docker exec -it <c-id> bash
-        Docker exec -it <c-id> sh
-        Docker run -d -P exec image mkdir/home
-        Docker inspect <c-id>
-        Docker log <c-id>
-        Docker cp text.txt <c-id>:/home/ubuntu/
-        Docker run -d -P –name <c-name> imagename:version
-        Docker cp text.txt <c-id>:/home/file.txt /mnt/
-        Docker mv text.txt <c-id>:/home/file.txt /mnt/
 

V -07
-        Docker port range –32768-6100
-        ECR(ee)
-        Docker pull image
-        Docker push docker-id
-        Docker tag <name> image id
 
“In the Community Edition, you can create only one private repository. In the Enterprise Edition, you can create unlimited private repositories.” 
 
-        Docker tag <c-id>  <docker-hub user name >/<imagename>
-        Docker push  <docker-hub user name >/<imagename>
-        Docker build -t  <imagename> .
-        Docker rmi ‘docker images’
-        Docker system prune
-        Docker save -o tomcat.tar tomcat
-        Docker commit <c-id>
 
 
V – 08
                                 	                           Docker Network
 
-        None – container doesn’t get any ip assigned
-        Overlay – to connect two diff container present in two diff nodes u use overlay
-        Bridge – will assign ip out of network pool of docker
-        Host – assign nodes server ip to connect
-        Ipvlan – ipv4/ipv6 can manipulate ipv4-ipv6
-        Macvlan – physical server ip is mapped to container
 
 
Command
-        Docker network ps
-        Docker network create –subnet “192.168.0.0/16” --driver bridge newnetwork
-        Docker run -d -P --network  newnetwork ngin
-        Docker run -d -P --network  host httpd
-        Docker run -d -P --network  none tomcat
-        Docker network rm <network id>
         
“ network for chuck docker network (network churck)<docker networking is crazy!!(you need to learn it )>
 
 
V -09
                                      	                 Docker Volume
 
Persistent volume-
Command
-        Docker volume
-        Docker volume ls
-        Docker create newvoll #/var/lib/docker/volumes
-        Docker -d -p -v newvoll:/usr/local/apache2/htdocs/  httpd
-        Docker -d -p -v newvoll:/usr/share/nginx/html/ nginx
-        Root dir location - /var/lib/docker/volumes
-        Mkdir /mnt/voldir
-        Docker -d -p -v /mnt/voldir:/usr/local/tomcat/ tomcat
-        Docker run -d -p 80:80 -v newvoll:/usr/local/apache2/htdocs/  httpd



Practical docker volume
 
Command
-        Apt update && apt install docker.io -y
-        Docker run -d -P httpd:latest
-        Docker inspect <c-id>
-        Docker volume create newvoll
-        Docker volume ls
-        Cd /var/lib/docker/volumes
-        Docker  run -d -P -v newvoll:/usr/local/apache2/htdocs/  httpd
-        Docker ps
-        Cd newvoll
-        Ls
-        Cat index.html
-        Vim index.html
-        Docker inspect <c-id> | grep “ mounts”
-        Docker inspect <c-id>
-        Cd /mnt
-        Ls
-        Docker -d -p -v /mnt/voldir:/usr/local/tomcat/ tomcat
-        Docker inspect <c-id>
-        Docker rm <volume-id>
-        Docker volume  rm <volume name/newvoll>
 
V -10
Docker file
 
LABEL -for tags and labelling
FROM -  ubuntu, centos, Debian, httptd, nginx , -- in this instruction we basically setup base image for a container/docker image
RUN - apt install nginx -y , apt uninstall unzip, mkdir , -- to execute any command in the build process of the image we use run instruction
CMD - [nginx -g daemon on] run your default process to get your container in running state
ENTRYPOINT - [“nginx” “-g” “daemon on;”] ] run your default process to get your container in running state
ENV - we pass variable pass
ARG - we pass variables in image/container , a = tom , b = cat
COPY -  if you want  to copy a file from a local location into container image
ADD - if you want to download a file from a remote location into container/image
ECPOSE - the port on which your image/container will be expose
USER - to use switch user / to decide or switch user in the docker image we use user
WORKDIR - cd /mnt/ cd/tmp ,   to change a particular directory from one location to another
 
 
Practical
 
     https://github.com/dipakkokate/Kockroach/blob/main/project/cdecb1/dockerfile
Apt update

Apt install docker.io -y

Vim Dockerfile
   
FROM ubuntu:latest

LABEL devops_engg="sahil"

RUN apt update && apt install -y nginx

COPY index.html /usr/share/nginx/html/index.html

EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]
 
Echo “Hello Sahil, Welcome to Docker!”  > index.html
docker build -t sahil-nginx:v1 .
docker images
docker run -d -p 80:80 --name myweb sahil-nginx:v1
docker ps


 
V-12                                                        Docker Compose
 
Docker compose up -d  – run yaml file in  bg
 Docker compose up   – run yaml file in  fg
 
