### instructions to build docker images are in Dockerfile

builds docker image (. is the path to Dockerfile)  
**docker build -t name:tag .**  
(tag is optional)  

to see all the images in local directory  
docker images  

to run docker image in container  
docker run image_name  

as docker run images in containers, application can't be accessed. we need to map port using -p option  
Run container in background mode using -d option  
container can be named using --name option, else docker assigns some random name  
**docker run -p 8080:80 --name container_name -d image_name**  
(host_port:container_port)  

to remove docker image  
docker rmi image_id  

to list all the running containers  
docker ps  

to list running + stopped containers  
docker ps -a  

to start and stop containers (these can be used after running run command)  
docker start container_name  
docker stop container_name  

to remove container (this doesn't delete docker image)  
docker rm container_name  

to see logs for a particular container  
docker logs container_name  

to push docker image to docker hub/repo  
docker push image_name  

to remove all dangling images at once:  
docker rmi $(docker images -f "dangling=true" -q)  

to remove all running containers  
docker container rm $(docker container ls -aq)  

to execute any shell command in running docker container:  
**docker exec -it container_name /bin/sh**  

below command starts container, opens shell (you can execute command) and on exiting, container will be removed:  
**docker run --rm -it --entrypoint=/bin/sh 885ee099bd02**

### instructions to start the containers are in docker-compose.yml
docker-compose pull forecast-revolution-service  

docker-compose up -d  
docker-compose up --no-deps -d app_name (as present in docker-compose.yml file)  

docker-compose down  

**docker-compose.yml file structure**  
ports:
"8081:8082" (host_port:container_port)

