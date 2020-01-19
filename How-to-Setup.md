# Worker
The Worker run as Docker Containers on seperate processes to simulate a distributed System. To start up the System you need to follow these Steps
1. Create a Network named "mainNet" with docker network create mainNet
2. You can startup individual docker images by:
 1. Choosing an unique identifier for the Docker Image
 2. Create a volume with whatever you wanna call it (You can use the id in the name)
 3. Build the Docker Image with docker build -t <RepoName> <directory> (This can take awhile since its download the Maven Dependencys aswell
 4. Run the Docker file with docker run --rm -v <Volume_name>:/shared --name <ContainerName> --network mainNet -p <external_port>:8080 <repoName>

4. You can also use the Docker-compose file and start building/upping the containers. The docker-compose has 4 predefined Containers with volumes attached.