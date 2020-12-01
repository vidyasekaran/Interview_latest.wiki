# Docker in Action

### docker help will display information about the basic syntax

### docker help cp  - display a usage pattern 

1. Creating and starting a new container

docker run --detach --name web nginx:latest (Docker will install nginx:latest from the NGINX repository hosted on Docker Hub).

2. docker run --interactive --tty --link web:web --name web_test busybox:latest /bin/sh

--interactive option tells Docker to keep the standard input stream (stdin)
--tty option tells Docker to allocate a virtual terminal for the container which willallow you to pass signals to the container

From this shell you can run a command to verify that your web server is running correctly:
wget -O - http://web:80/


2.2.3 Listing, stopping, restarting, and viewing output of containers

docker ps

The best way to do that is to examine the logs for each container. Start with the web container:

docker logs web

2.3 Solved problems and the PID namespace

docker run -d --name namespaceA busybox:latest /bin/sh -c "sleep 30000"
docker run -d --name namespaceB busybox:latest /bin/sh -c "nc -l -p 0.0.0.0:80"

docker exec namespaceA ps
docker exec namespaceB ps 

Command b above should generate a process list similar to the following:

PID USER COMMAND
 1 root /bin/sh -c sleep 30000
 5 root sleep 30000
 6 root ps


Command c above should generate a slightly different process list:

PID USER COMMAND
 1 root /bin/sh -c nc -l -p 0.0.0.0:80
 7 root nc -l -p 0.0.0.0:80
 8 root ps

In this example you use the docker exec command to run additional processes in a running container. In this case the command you use is called ps, which shows all the running processes and their PID. From the output it’s clear to see that each container has a process with PID 1.

docker run --pid host busybox:latest ps   -- Should list all processes running on the computer

2.4.1 Flexible container identification

docker run -d --name webid nginx     - Create a container named "webid"
docker run -d --name webid nginx     - Create another container named "webid"

The second command here will fail with a conflict error: FATA[0000] Error response from daemon: Conflict. The name "webid" is already in use by container 2b5958ba6a00. You have to delete (or rename) that container to be able to reuse that name.

docker rename webid webid-old  -  Rename the current web container to "webid-old"
docker run -d --name webid nginx  - Create another container named "webid"


docker run -d -p 80:80 --name lamp-test tutum/lamp

You can see what processes are running inside this container by using the docker top command:

docker top lamp-test






Good docker I learnt from

https://cognizant.udemy.com/course/docker-and-kubernetes-the-complete-guide/learn/lecture/11437124?start=0#content




https://www.edureka.co/blog/interview-questions/docker-interview-questions/
https://www.geeksforgeeks.org/virtualization-cloud-computing-types/
https://hackernoon.com/what-is-containerization-83ae53a709a6

1. What is Hypervisor?

A hypervisor is a software that makes virtualization possible. It is also called Virtual Machine Monitor. It divides the host system and allocates the resources to each divided virtual environment. You can basically have multiple OS on a single host system. There are two types of Hypervisors:

Type 1: It’s also called Native Hypervisor or Bare metal Hypervisor. It runs directly on the underlying host system. It has direct access to your host’s system hardware and hence does not require a base server operating system.
Type 2: This kind of hypervisor makes use of the underlying host operating system. It’s also called Hosted Hypervisor.

2. What is virtualization?

Virtualization in Cloud Computing. Virtualization is the "creation of a virtual (rather than actual) version of something, such as a server, a desktop, a storage device, an operating system or network resources".

3. What is containerization?

Containerization involves bundling an application together with all of its related configuration files, libraries and dependencies required for it to run in an efficient and bug-free way across different computing environments.

The most popular containerization ecosystems are Docker and Kubernetes.

4. Difference between virtualization and containerization?

Container provide application level abstraction, whereas Virtual machines are an abstraction of the hardware layer.

Containers provide an isolated environment for running the application. The entire user space is explicitly dedicated to the application. Any changes made inside the container is never reflected on the host or even other containers running on the same host. Containers are an abstraction of the application layer. Each container is a different application

Whereas in Virtualization, hypervisors provide an entire virtual machine to the guest(including Kernal). Virtual machines are an abstraction of the hardware layer. Each VM is a physical machine.

5. What is Docker?

Docker is a containerization platform which packages your application and all its dependencies together in the form of containers so as to ensure that your application works seamlessly in any environment, be it development, test or production. Docker containers, wrap a piece of software in a complete filesystem that contains everything needed to run: code, runtime, system tools, system libraries, etc. It wraps basically anything that can be installed on a server. This guarantees that the software will always run the same, regardless of its environment.

6. What is a Docker Container?

Docker containers include the application and all of its dependencies. It shares the kernel with other containers, running as isolated processes in user space on the host operating system. Docker containers are not tied to any specific infrastructure: they run on any computer, on any infrastructure, and in any cloud. Docker containers are basically runtime instances of Docker images.

7. What are Docker Images?

Docker image is the source of Docker container. In other words, Docker images are used to create containers. When a user runs a Docker image, an instance of a container is created. These docker images can be deployed to any Docker environment.

8. What is Docker Hub?
Docker images create docker containers. There has to be a registry where these docker images live. This registry is Docker Hub. Users can pick up images from Docker Hub and use them to create customized images and containers. Currently, the Docker Hub is the world’s largest public repository of image containers.

List of docker commands to build microservices and deploy

1. Commands in DockerFile

From openjdk:8
copy ./target/employee-producer-0.0.1-SNAPSHOT.jar employee-producer-0.0.1-SNAPSHOT.jar
CMD ["java","-jar","employee-producer-0.0.1-SNAPSHOT.jar"]

2. Start docker 

systemctl start docker

3. go to the location where jar present in  point 1 and exectue

docker image build -t employee-producer .

4. run the docker image 

docker container run --name producer -p 8080:8080 -d employer-producer