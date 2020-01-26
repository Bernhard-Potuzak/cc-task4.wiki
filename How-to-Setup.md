# Worker
The Worker run as Docker Containers on seperate processes to simulate a distributed System. To start up the System you need to follow these Steps
1. Create a Network named "mainNet" with docker network create mainNet
2. You can startup individual docker images by:
3. Choosing an unique identifier for the Docker Image
4. Create a volume with whatever you wanna call it (You can use the id in the name)
5. Build the Docker Image with docker build -t <RepoName> <directory> (This can take awhile since its download the Maven Dependencys aswell
6. Run the Docker file with docker run --rm -v <Volume_name>:/shared --name <ContainerName> --network mainNet -p <external_port>:8080 <repoName>

You can also use the Docker-compose file and start the containers. Before you use the docker compose you need to build the Worker and name the image worker. The docker-compose has 4 predefined Containers with volumes attached. The Volumes are created automatically if they not exist