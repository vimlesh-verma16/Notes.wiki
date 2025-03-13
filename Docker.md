Docker in one video: https://www.youtube.com/watch?v=9bSbNNH4Nqw

Notes: 
![alt text](image-1.png)


![alt text](image.png)

![alt text](image-2.png)

Docker installation on EC2: 
Create an instance of EC2 with key value pair and do ssh  
click on connect -> do ssh now 

```
B:\Lecture's\AWS\pems>move "C:\Users\Vimlesh\Downloads\Docker_practice.pem" "C:\Users\Vimlesh\.ssh\"
        1 file(s) moved.

B:\Lecture's\AWS\pems>icacls C:\Users\Vimlesh\.ssh\Docker_practice.pem /inheritance:r
processed file: C:\Users\Vimlesh\.ssh\Docker_practice.pem
Successfully processed 1 files; Failed processing 0 files

B:\Lecture's\AWS\pems>icacls C:\Users\Vimlesh\.ssh\Docker_practice.pem /grant:r "Vimlesh:R"
processed file: C:\Users\Vimlesh\.ssh\Docker_practice.pem
Successfully processed 1 files; Failed processing 0 files

B:\Lecture's\AWS\pems> ssh -i C:\Users\Vimlesh\.ssh\Docker_practice.pem ubuntu@ec2-52-200-125-246.compute-1.amazonaws.com
Welcome to Ubuntu 24.04.1 LTS (GNU/Linux 6.8.0-1021-aws x86_64)
```

Commands for ubuntu 
Clear for clearing ubuntu
```
ubuntu@ip-172-31-22-77:~$ sudo apt-get update
ubuntu@ip-172-31-22-77:~$ sudo apt-get install docker.io
ubuntu@ip-172-31-22-77:~$ sudo systemctl status docker
ubuntu@ip-172-31-22-77:~$ docker ps
ubuntu@ip-172-31-22-77:~$ whoami
ubuntu@ip-172-31-22-77:~$ sudo usermod -aG docker $USER
ubuntu@ip-172-31-22-77:~$ docker ps
ubuntu@ip-172-31-22-77:~$ newgrp docker
ubuntu@ip-172-31-22-77:~$ docker ps
CONTAINER ID   IMAGE     COMMAND   CREATED   STATUS    PORTS     NAMES
ubuntu@ip-172-31-22-77:~$ docker login
Log in with your Docker ID or email address to push and pull images from Docker Hub. If you don't have a Docker ID, head over to https://hub.docker.com/ to create one.
You can log in with your password or a Personal Access Token (PAT). Using a limited-scope PAT grants better security and is required for organizations using SSO. Learn more at https://docs.docker.com/go/access-tokens/

Username: vimleshverma16
Password:
WARNING! Your password will be stored unencrypted in /home/ubuntu/.docker/config.json.
Configure a credential helper to remove this warning. See
https://docs.docker.com/engine/reference/commandline/login/#credentials-store

Login Succeeded
ubuntu@ip-172-31-22-77:~$ docker pull hello-world
ubuntu@ip-172-31-22-77:~$ docker images
ubuntu@ip-172-31-22-77:~$ docker run hello-world
ubuntu@ip-172-31-22-77:~$ docker pull mysql
ubuntu@ip-172-31-22-77:~$ docker images
docker stop container if for stoping container 
```
DockerFile -> Image -> Container


login steps in Docker login
Use username from dockerhub as vimeshverma16
generate the Personal Access Token paste the token with right click it will be invisible hit enter 

Cloning and running a java Project
```
Last login: Tue Mar 11 17:16:29 2025 from 101.0.62.207
ubuntu@ip-172-31-22-77:~$ ls
ubuntu@ip-172-31-22-77:~$ mkdir projects
ubuntu@ip-172-31-22-77:~$ cd projects/
ubuntu@ip-172-31-22-77:~/projects$ git clone https://github.com/LondheShubham153/simple-java-docker.git
Cloning into 'simple-java-docker'...
remote: Enumerating objects: 13, done.
remote: Counting objects: 100% (4/4), done.
remote: Compressing objects: 100% (4/4), done.
remote: Total 13 (delta 0), reused 0 (delta 0), pack-reused 9 (from 1)
Receiving objects: 100% (13/13), done.
ubuntu@ip-172-31-22-77:~/projects$ cd simple-java-docker/
ubuntu@ip-172-31-22-77:~/projects/simple-java-docker$ ls
Dockerfile  README.md  src
ubuntu@ip-172-31-22-77:~/projects/simple-java-docker$ rm -v Dockerfile
removed 'Dockerfile'
ubuntu@ip-172-31-22-77:~/projects/simple-java-docker$ vim Dockerfile
ubuntu@ip-172-31-22-77:~/projects/simple-java-docker$ docker build -t java-app .
ubuntu@ip-172-31-22-77:~/projects/simple-java-docker$ docker images
REPOSITORY    TAG             IMAGE ID       CREATED         SIZE
java-app      latest          3315249a58c0   3 minutes ago   326MB
mysql         latest          5568fddd4f66   6 weeks ago     797MB
hello-world   latest          74cc54e27dc4   6 weeks ago     10.1kB
openjdk       17-jdk-alpine   264c9bdce361   3 years ago     326MB
ubuntu@ip-172-31-22-77:~/projects/simple-java-docker$ docker run java-app
Hello, Docker! Current date: Tue Mar 11 19:01:30 GMT 2025
[Finished] Container ran succesfully
```
DockerFile Steps :- 
```
# Pull a base image that gives all required Librarries and tools
FROM openjdk:17-jdk-alpine

# Create a folder where app CODE will be stored
WORKDIR /app

# Copy source code from your Host Machine to container
COPY src/Main.java /app/Main.java

# Compile the application code
RUN javac Main.java

# Run the Java application when the container starts
CMD ["java", "Main"]

Exit vim with :wq
```

Making a docker File for Python Flask
```
FROM Python:3.7

WORKDIR /app

COPY . .

RUN pip install -r requirements.txt

ENTRYPOINT ["python","run.py"]
```
Now write Command:
```
ubuntu@ip-172-31-22-77:~/projects/flask-app-ecs$ docker build -t flask-app .
ubuntu@ip-172-31-22-77:~/projects/flask-app-ecs$ docker run -d -p 80:80 flask-app
f37607d23986a9347821a1c19c2f9dd0988563f96cd4f1d8a201363699ef85c7
ubuntu@ip-172-31-22-77:~/projects/flask-app-ecs$ docker ps
CONTAINER ID   IMAGE       COMMAND           CREATED              STATUS              PORTS                               NAMES
f37607d23986   flask-app   "python run.py"   About a minute ago   Up About a minute   0.0.0.0:80->80/tcp, :::80->80/tcp   loving_yonath
ubuntu@ip-172-31-22-77:~/projects/flask-app-ecs$ docker logs f37607d23986
 * Serving Flask app 'app'
 * Debug mode: on
WARNING: This is a development server. Do not use it in a production deployment. Use a production WSGI server instead.
 * Running on all addresses (0.0.0.0)
 * Running on http://127.0.0.1:80
 * Running on http://172.17.0.2:80
Press CTRL+C to quit
 * Restarting with stat
 * Debugger is active!
 * Debugger PIN: 841-337-435

ubuntu@ip-172-31-22-77:~/projects/flask-app-ecs$ docker attach f37607d23986
ubuntu@ip-172-31-22-77:~/projects/flask-app-ecs$ docker stop f37607d23986
f37607d23986
ubuntu@ip-172-31-22-77:~/projects/flask-app-ecs$ docker start f37607d23986
```
Edit Inbound rules
![alt text](image-3.png)


#### Docker Network's
```
ubuntu@ip-172-31-22-77:~$ docker network ls
NETWORK ID     NAME      DRIVER    SCOPE
cbd041c62e97   bridge    bridge    local
4ec915716107   host      host      local
9cdbc1cda4d8   none      null      local
ubuntu@ip-172-31-22-77:~$ docker network create mynetwork -d bridge 
4c149fbdf07da40d4b206831437ded4a446aa399f9272807451bb6cb947d3da0
ubuntu@ip-172-31-22-77:~$ docker network ls
NETWORK ID     NAME        DRIVER    SCOPE
cbd041c62e97   bridge      bridge    local
4ec915716107   host        host      local
4c149fbdf07d   mynetwork   bridge    local
9cdbc1cda4d8   none        null      local

ubuntu@ip-172-31-22-77:~$ cd projects/
ubuntu@ip-172-31-22-77:~/projects$ cd two-tier-flask-app/
ubuntu@ip-172-31-22-77:~/projects/two-tier-flask-app$ ls
ubuntu@ip-172-31-22-77:~/projects/two-tier-flask-app$ docker build -t two-tier-backend .
ubuntu@ip-172-31-22-77:~/projects/two-tier-flask-app$ docker images
ubuntu@ip-172-31-22-77:~/projects/two-tier-flask-app$ docker run -d -p 5000:5000 -e MYSQL_HOST=mysql -e MYSQL_USER=root -e MYSQL_PASSWORD=root -e MYSQL_DB=devops two-ti
er-backend:latest
ubuntu@ip-172-31-22-77:~/projects/two-tier-flask-app$ docker ps
ubuntu@ip-172-31-22-77:~/projects/two-tier-flask-app$ docker ps -a
ubuntu@ip-172-31-22-77:~/projects/two-tier-flask-app$ docker logs 9249b9f7260a
ubuntu@ip-172-31-22-77:~/projects/two-tier-flask-app$ docker network create -d bridge two-tier
ubuntu@ip-172-31-22-77:~/projects/two-tier-flask-app$ docker network ls
ubuntu@ip-172-31-22-77:~/projects/two-tier-flask-app$ docker run -d --name mysql --network two-tier -e MYSQL_ROOT_PASSWORD=root -e MYSQL_DATABASE=devops mysql
c09f425d70008ffd9103cb7e801f4b91f8bbfbd206b549c70d3d227d69eea682
ubuntu@ip-172-31-22-77:~/projects/two-tier-flask-app$ docker run -d -p 5000:5000 --network two-tier -e MYSQL_HOST=mysql -e MYSQL_USER=root -e MYSQL_PASSWORD=root -e MYS
QL_DB=devops two-tier-backend:latest
5ab2f42a2d831caad5a47ea7ea4cc6d1b4d7e8142c2f26758933947d3e2b4c19
ubuntu@ip-172-31-22-77:~/projects/two-tier-flask-app$ docker ps
ubuntu@ip-172-31-22-77:~/projects/two-tier-flask-app$ docker network inspect two tier
ubuntu@ip-172-31-22-77:~/projects/two-tier-flask-app$ docker ps
CONTAINER ID   IMAGE                     COMMAND                  CREATED          STATUS          PORTS                                       NAMES
5ab2f42a2d83   two-tier-backend:latest   "python app.py"          27 minutes ago   Up 26 minutes   0.0.0.0:5000->5000/tcp, :::5000->5000/tcp   keen_goldberg
c09f425d7000   mysql                     "docker-entrypoint.s…"   28 minutes ago   Up 28 minutes   3306/tcp, 33060/tcp                         mysql
ubuntu@ip-172-31-22-77:~/projects/two-tier-flask-app$ docker exec -it c09f425d7000 bash
```

After all this edit inbound rules add custom TCP with 5000 
do like this remove 's and with public ip:5000
http://34.235.89.124:5000/






Docker Commands :- 
1. docker run -it <image_name>
2. docker exec <container> <command>
3. docker images 
4. docker images ls
5. docker container ls
6. docker run -it -p portno.:portno. [Image_name]mailhog/mailhog