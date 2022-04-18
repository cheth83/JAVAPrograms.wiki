### Why Docker
Docker provides benefits like encapsulation, isolation, portability, and control of the application.  
Docker isolate a single application and its dependencies — all of the external software libraries the app requires to run — both from the underlying operating system and from other containers. All of the containerized apps share a single, common operating system (either Linux or Windows), but they are compartmentalized from one another and from the system at large.  
Containers are a standardized unit of software that allows developers to isolate their app from its environment, solving the “it works on my machine” headache.  
You can run your Docker container on any OS-compatible host (Linux or Windows) that has the Docker runtime installed.  
Docker containers are small (megabytes), and use far less memory than VM's & thus saves IT cost. They start instantly.  
If 2 applications wants to use different versions of S/W, it's easy to change in containers and run in same server.  
In Docker image, I can include other dependent S/W as well like appD app agent.

Virtual machines are large (gigabytes), each one containing a full operating system. Portability of VMs is limited.  


**Docker Compose** provides a way to orchestrate multiple containers that work together. Examples include a service that processes requests and a front-end web site, or a service that uses a supporting function such as a Redis cache.  
Configuration settings such as volume mounts for the container, port mappings, and environment variables can be declared in the docker-compose YML files.  


### instructions to build docker images are in Dockerfile

`docker build --build-arg varName=value -t name:tag .` builds docker image. (. is the path to Dockerfile). (arg & tag are optional)  

`docker images` to see all the images in local directory    

`docker run image_name` to run docker image in container  
  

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


`docker logs container_name` or `docker logs --tail 100 container_name`  to see logs for a particular container  

to push docker image to docker hub/repo  
docker push image_name  

to remove all dangling images at once:  
docker rmi $(docker images -f "dangling=true" -q)  

to remove all running containers  
docker container rm $(docker container ls -aq)  

to execute any shell command in running docker container:  
**docker exec -it container_name /bin/sh**  

below command starts container, opens shell (you can execute command) and on exiting, container will be removed:  
**`docker run --rm -it --entrypoint=/bin/sh 885ee099bd02`**

### instructions to start the containers are in docker-compose.yml
`docker-compose pull forecast-revolution-service`  
`docker-compose up -d` (run all containers mentioned in docker-compose.yml file)  
`docker-compose up --no-deps -d app_name` (as present in docker-compose.yml file)  
`docker-compose down`  

**docker-compose.yml file structure**  
ports:
"8081:8082" (host_port:container_port)  

copy files from container to host:  
**docker cp** container_id_or_name:/path_to_file_or_dir /host path  
ex: `docker cp f634f0239f7a:/app/appdynamics-app-agent/ver20.8.0.30686/logs .`  


