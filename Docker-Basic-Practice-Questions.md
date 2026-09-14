Here are basic Docker hands-on practice questions with solutions. Try to solve each one yourself before checking the answer.

Create and Run a Container
Question: Run an Ubuntu container in interactive mode.

Solution:

docker run -it ubuntu bash

List Running Containers
Question: Display all currently running containers.

Solution:

docker ps

List All Containers
Question: Display all containers, including stopped ones.

Solution:

docker ps -a

Stop a Running Container
Question: Stop a container named web.

Solution:

docker stop web

Start a Stopped Container
Question: Start the web container.

Solution:

docker start web

Restart a Container
Question: Restart the web container.

Solution:

docker restart web

Rename a Container
Question: Rename container web to nginx-web.

Solution:

docker rename web nginx-web

Delete a Stopped Container
Question: Delete the container nginx-web.

Solution:

docker rm nginx-web

Force Delete a Running Container
Question: Delete a running container named web.

Solution:

docker rm -f web

Access a Running Container
Question: Open a shell inside a running Ubuntu container.

Solution:

docker exec -it <container_name> bash

View Container Logs
Question: Display logs of the web container.

Solution:

docker logs web

Follow Live Logs
Question: View logs continuously.

Solution:

docker logs -f web

Inspect a Container
Question: Display detailed information about web.

Solution:

docker inspect web

Check Resource Usage
Question: View CPU and memory usage of all running containers.

Solution:

docker stats

Limit Memory
Question: Run an Ubuntu container with 512 MB memory.

Solution:

docker run -it --memory=512m ubuntu bash

Limit CPU
Question: Run a container using only one CPU.

Solution:

docker run -it --cpus="1" ubuntu bash

Run Container in Background
Question: Run an Nginx container in detached mode.

Solution:

docker run -d --name web nginx

Port Mapping
Question: Run Nginx and expose port 80 as 8080.

Solution:

docker run -d -p 8080:80 nginx

Troubleshoot a Restarting Container
Question: A container keeps restarting. What commands would you use?

Solution:

docker ps -a
docker logs <container_name>
docker inspect <container_name>
docker events

Remove All Stopped Containers
Question: Delete all stopped containers.

Solution:

docker container prune

Pull an Image
Question: Download the latest Ubuntu image.

Solution:

docker pull ubuntu

List Images
Question: Display all downloaded images.

Solution:

docker images

Remove an Image
Question: Delete the Ubuntu image.

Solution:

docker rmi ubuntu

Copy File into Container
Question: Copy test.txt into /tmp.

Solution:

docker cp test.txt web:/tmp/

Copy File from Container
Question: Copy /etc/hosts from the container.

Solution:

docker cp web:/etc/hosts .

Quick Interview Revision Commands

Task Command

Run container docker run
Running containers docker ps
All containers docker ps -a
Stop docker stop
Start docker start
Restart docker restart
Delete docker rm
Force delete docker rm -f
Rename docker rename
Execute command docker exec -it
Logs docker logs
Inspect docker inspect
Resource usage docker stats
Images docker images
Pull image docker pull
Remove image docker rmi
Copy files docker cp
Prune stopped containers docker container prune

These exercises cover the basic Docker commands that are commonly asked in interviews and used in day-to-day DevOps work.
