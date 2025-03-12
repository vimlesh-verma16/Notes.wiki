```
ubuntu@ip-172-31-22-77:~$ sudo systemctl status docker
● docker.service - Docker Application Container Engine
     Loaded: loaded (/usr/lib/systemd/system/docker.service; enabled; preset: enabled)
     Active: active (running) since Tue 2025-03-11 17:20:39 UTC; 3min 19s ago
TriggeredBy: ● docker.socket
       Docs: https://docs.docker.com
   Main PID: 2293 (dockerd)
      Tasks: 9
     Memory: 35.3M (peak: 37.5M)
        CPU: 237ms
     CGroup: /system.slice/docker.service
             └─2293 /usr/bin/dockerd -H fd:// --containerd=/run/containerd/containerd.sock

Mar 11 17:20:38 ip-172-31-22-77 systemd[1]: Starting docker.service - Docker Application Container Engine...
Mar 11 17:20:38 ip-172-31-22-77 dockerd[2293]: time="2025-03-11T17:20:38.804108157Z" level=info msg="Starting up"
Mar 11 17:20:38 ip-172-31-22-77 dockerd[2293]: time="2025-03-11T17:20:38.806210565Z" level=info msg="detected 127.0.0.53 nameserver, assuming systemd-resolved, so usin>Mar 11 17:20:38 ip-172-31-22-77 dockerd[2293]: time="2025-03-11T17:20:38.956843216Z" level=info msg="Loading containers: start."
Mar 11 17:20:39 ip-172-31-22-77 dockerd[2293]: time="2025-03-11T17:20:39.186702639Z" level=info msg="Loading containers: done."
Mar 11 17:20:39 ip-172-31-22-77 dockerd[2293]: time="2025-03-11T17:20:39.208106161Z" level=info msg="Docker daemon" commit="26.1.3-0ubuntu1~24.04.1" containerd-snapsho>Mar 11 17:20:39 ip-172-31-22-77 dockerd[2293]: time="2025-03-11T17:20:39.208186826Z" level=info msg="Daemon has completed initialization"
Mar 11 17:20:39 ip-172-31-22-77 dockerd[2293]: time="2025-03-11T17:20:39.254179859Z" level=info msg="API listen on /run/docker.sock"
Mar 11 17:20:39 ip-172-31-22-77 systemd[1]: Started docker.service - Docker Application Container Engine.
ubuntu@ip-172-31-22-77:~$ docker ps
permission denied while trying to connect to the Docker daemon socket at unix:///var/run/docker.sock: Get "http://%2Fvar%2Frun%2Fdocker.sock/v1.45/containers/json": dial unix /var/run/docker.sock: connect: permission denied
ubuntu@ip-172-31-22-77:~$ whoami
ubuntu
ubuntu@ip-172-31-22-77:~$ sudo usermod -aG docker $USER
ubuntu@ip-172-31-22-77:~$ docker ps
permission denied while trying to connect to the Docker daemon socket at unix:///var/run/docker.sock: Get "http://%2Fvar%2Frun%2Fdocker.sock/v1.45/containers/json": dial unix /var/run/docker.sock: connect: permission denied
ubuntu@ip-172-31-22-77:~$ newgrp docker
ubuntu@ip-172-31-22-77:~$ docker ps
CONTAINER ID   IMAGE     COMMAND   CREATED   STATUS    PORTS     NAMES
ubuntu@ip-172-31-22-77:~$ docker login
Log in with your Docker ID or email address to push and pull images from Docker Hub. If you don't have a Docker ID, head over to https://hub.docker.com/ to create one.
You can log in with your password or a Personal Access Token (PAT). Using a limited-scope PAT grants better security and is required for organizations using SSO. Learn more at https://docs.docker.com/go/access-tokens/

Username: vimleshverma16
Password:
Error response from daemon: Get "https://registry-1.docker.io/v2/": unauthorized: incorrect username or password
ubuntu@ip-172-31-22-77:~$ docker login
Log in with your Docker ID or email address to push and pull images from Docker Hub. If you don't have a Docker ID, head over to https://hub.docker.com/ to create one.
You can log in with your password or a Personal Access Token (PAT). Using a limited-scope PAT grants better security and is required for organizations using SSO. Learn more at https://docs.docker.com/go/access-tokens/

Username: vimleshverma16
Password:
Error response from daemon: Get "https://registry-1.docker.io/v2/": unauthorized: incorrect username or password
ubuntu@ip-172-31-22-77:~$ docker login
Log in with your Docker ID or email address to push and pull images from Docker Hub. If you don't have a Docker ID, head over to https://hub.docker.com/ to create one.
You can log in with your password or a Personal Access Token (PAT). Using a limited-scope PAT grants better security and is required for organizations using SSO. Learn more at https://docs.docker.com/go/access-tokens/

Username: vimleshverma16
Password:
Error response from daemon: Get "https://registry-1.docker.io/v2/": unauthorized: incorrect username or password
ubuntu@ip-172-31-22-77:~$ docker login
Log in with your Docker ID or email address to push and pull images from Docker Hub. If you don't have a Docker ID, head over to https://hub.docker.com/ to create one.
You can log in with your password or a Personal Access Token (PAT). Using a limited-scope PAT grants better security and is required for organizations using SSO. Learn more at https://docs.docker.com/go/access-tokens/

Username: vimleshverma16
Password:
Error: Password Required
ubuntu@ip-172-31-22-77:~$
ubuntu@ip-172-31-22-77:~$
ubuntu@ip-172-31-22-77:~$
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
Using default tag: latest
latest: Pulling from library/hello-world
e6590344b1a5: Pull complete
Digest: sha256:bfbb0cc14f13f9ed1ae86abc2b9f11181dc50d779807ed3a3c5e55a6936dbdd5
Status: Downloaded newer image for hello-world:latest
docker.io/library/hello-world:latest
ubuntu@ip-172-31-22-77:~$ docker image

Usage:  docker image COMMAND

Manage images

Commands:
  build       Build an image from a Dockerfile
  history     Show the history of an image
  import      Import the contents from a tarball to create a filesystem image
  inspect     Display detailed information on one or more images
  load        Load an image from a tar archive or STDIN
  ls          List images
  prune       Remove unused images
  pull        Download an image from a registry
  push        Upload an image to a registry
  rm          Remove one or more images
  save        Save one or more images to a tar archive (streamed to STDOUT by default)
  tag         Create a tag TARGET_IMAGE that refers to SOURCE_IMAGE

Run 'docker image COMMAND --help' for more information on a command.
ubuntu@ip-172-31-22-77:~$ docker images
REPOSITORY    TAG       IMAGE ID       CREATED       SIZE
hello-world   latest    74cc54e27dc4   6 weeks ago   10.1kB
ubuntu@ip-172-31-22-77:~$ docker run hello-world

Hello from Docker!
This message shows that your installation appears to be working correctly.

To generate this message, Docker took the following steps:
 1. The Docker client contacted the Docker daemon.
 2. The Docker daemon pulled the "hello-world" image from the Docker Hub.
    (amd64)
 3. The Docker daemon created a new container from that image which runs the
    executable that produces the output you are currently reading.
 4. The Docker daemon streamed that output to the Docker client, which sent it
    to your terminal.

To try something more ambitious, you can run an Ubuntu container with:
 $ docker run -it ubuntu bash

Share images, automate workflows, and more with a free Docker ID:
 https://hub.docker.com/

For more examples and ideas, visit:
 https://docs.docker.com/get-started/

ubuntu@ip-172-31-22-77:~$ docker pull mysql
Using default tag: latest
latest: Pulling from library/mysql
43759093d4f6: Pull complete
d255dceb9ed5: Pull complete
23d22e42ea50: Pull complete
431b106548a3: Pull complete
2be0d473cadf: Pull complete
f56a22f949f9: Pull complete
277ab5f6ddde: Pull complete
df1ba1ac457a: Pull complete
cc9646b08259: Pull complete
893b018337e2: Pull complete
Digest: sha256:146682692a3aa409eae7b7dc6a30f637c6cb49b6ca901c2cd160becc81127d3b
Status: Downloaded newer image for mysql:latest
docker.io/library/mysql:latest
ubuntu@ip-172-31-22-77:~$ client_loop: send disconnect: Connection reset

B:\Lecture's\AWS\pems> ssh -i C:\Users\Vimlesh\.ssh\Docker_practice.pem ubuntu@ec2-52-200-125-246.compute-1.amazonaws.com
Welcome to Ubuntu 24.04.1 LTS (GNU/Linux 6.8.0-1021-aws x86_64)

 * Documentation:  https://help.ubuntu.com
 * Management:     https://landscape.canonical.com
 * Support:        https://ubuntu.com/pro

 System information as of Tue Mar 11 18:23:51 UTC 2025

  System load:  0.0               Processes:             111
  Usage of /:   45.6% of 6.71GB   Users logged in:       1
  Memory usage: 32%               IPv4 address for enX0: 172.31.22.77
  Swap usage:   0%

 * Ubuntu Pro delivers the most comprehensive open source security and
   compliance features.

   https://ubuntu.com/aws/pro

Expanded Security Maintenance for Applications is not enabled.

140 updates can be applied immediately.
47 of these updates are standard security updates.
To see these additional updates run: apt list --upgradable

1 additional security update can be applied with ESM Apps.
Learn more about enabling ESM Apps service at https://ubuntu.com/esm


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

[1]+  Stopped                 vim Dockerfile
ubuntu@ip-172-31-22-77:~/projects/simple-java-docker$ vim Dockerfile
ubuntu@ip-172-31-22-77:~/projects/simple-java-docker$ nana Dockerfile
Command 'nana' not found, did you mean:
  command 'nano' from deb nano (7.2-2ubuntu0.1)
  command 'nala' from deb nala (0.14.0)
  command 'nona' from deb hugin-tools (2023.0.0+dfsg-1)
  command 'nama' from deb nama (1.216-2)
Try: sudo apt install <deb name>
ubuntu@ip-172-31-22-77:~/projects/simple-java-docker$ nano Dockerfile
ubuntu@ip-172-31-22-77:~/projects/simple-java-docker$
ubuntu@ip-172-31-22-77:~/projects/simple-java-docker$ vim Dockerfile
ubuntu@ip-172-31-22-77:~/projects/simple-java-docker$ ls
Dockerfile  README.md  src
ubuntu@ip-172-31-22-77:~/projects/simple-java-docker$ docker build -t java-app .
DEPRECATED: The legacy builder is deprecated and will be removed in a future release.
            Install the buildx component to build images with BuildKit:
            https://docs.docker.com/go/buildx/

Sending build context to Docker daemon   80.9kB
Step 1/5 : FROM openjdk:17-jdk-alpine
17-jdk-alpine: Pulling from library/openjdk
5843afab3874: Pull complete
53c9466125e4: Pull complete
d8d715783b80: Pull complete
Digest: sha256:4b6abae565492dbe9e7a894137c966a7485154238902f2f25e9dbd9784383d81
Status: Downloaded newer image for openjdk:17-jdk-alpine
 ---> 264c9bdce361
Step 2/5 : WORKDIR /app
 ---> Running in 5ed95d213979
 ---> Removed intermediate container 5ed95d213979
 ---> 6f40d7919dc6
Step 3/5 : COPY src/Main.java /app/Main.java
 ---> 982ed9d0be20
Step 4/5 : RUN javac Main.java
 ---> Running in 1f077b53f58f
 ---> Removed intermediate container 1f077b53f58f
 ---> 7402d6be664b
Step 5/5 : CMD ["java", "Main"]
 ---> Running in 1bf28b005e6c
 ---> Removed intermediate container 1bf28b005e6c
 ---> 3315249a58c0
Successfully built 3315249a58c0
Successfully tagged java-app:latest
ubuntu@ip-172-31-22-77:~/projects/simple-java-docker$ docker images
REPOSITORY    TAG             IMAGE ID       CREATED         SIZE
java-app      latest          3315249a58c0   3 minutes ago   326MB
mysql         latest          5568fddd4f66   6 weeks ago     797MB
hello-world   latest          74cc54e27dc4   6 weeks ago     10.1kB
openjdk       17-jdk-alpine   264c9bdce361   3 years ago     326MB
ubuntu@ip-172-31-22-77:~/projects/simple-java-docker$ docker run java-app
Hello, Docker! Current date: Tue Mar 11 19:01:30 GMT 2025
ubuntu@ip-172-31-22-77:~/projects/simple-java-docker$ cd ..
ubuntu@ip-172-31-22-77:~/projects$ ls
simple-java-docker
ubuntu@ip-172-31-22-77:~/projects$ git clone https://github.com/LondheShubham153/flask-app-ecs.git
Cloning into 'flask-app-ecs'...
remote: Enumerating objects: 18, done.
remote: Counting objects: 100% (4/4), done.
remote: Compressing objects: 100% (3/3), done.
remote: Total 18 (delta 1), reused 1 (delta 1), pack-reused 14 (from 2)
Receiving objects: 100% (18/18), done.
Resolving deltas: 100% (2/2), done.
ubuntu@ip-172-31-22-77:~/projects$ cd flask-app-ecs/
ubuntu@ip-172-31-22-77:~/projects/flask-app-ecs$ ls
Dockerfile  Dockerfile-multi  README.md  app.py  requirements.txt  run.py
ubuntu@ip-172-31-22-77:~/projects/flask-app-ecs$ rm -v Dockerfile
removed 'Dockerfile'
ubuntu@ip-172-31-22-77:~/projects/flask-app-ecs$ cat requirements.txt
flask==2.2.2
Werkzeug==2.2.2
ubuntu@ip-172-31-22-77:~/projects/flask-app-ecs$ vim Dockerfile
ubuntu@ip-172-31-22-77:~/projects/flask-app-ecs$ ubuntu@ip-172-31-22-77:~/projects/flask-app-ecs$
ubuntu@ip-172-31-22-77:~/projects/flask-app-ecs$ Docker build -t flask-app .
Command 'Docker' not found, did you mean:
  command 'docker' from deb docker.io (24.0.7-0ubuntu4.1)
  command 'docker' from deb podman-docker (4.9.3+ds1-1ubuntu0.2)
Try: sudo apt install <deb name>
ubuntu@ip-172-31-22-77:~/projects/flask-app-ecs$ docker build -t flask-app .
DEPRECATED: The legacy builder is deprecated and will be removed in a future release.
            Install the buildx component to build images with BuildKit:
            https://docs.docker.com/go/buildx/

Sending build context to Docker daemon  72.19kB
Step 1/5 : FROM Python:3.7
invalid reference format: repository name (library/Python) must be lowercase
ubuntu@ip-172-31-22-77:~/projects/flask-app-ecs$ vim Dockerfile
ubuntu@ip-172-31-22-77:~/projects/flask-app-ecs$ docker build -t flask-app .
DEPRECATED: The legacy builder is deprecated and will be removed in a future release.
            Install the buildx component to build images with BuildKit:
            https://docs.docker.com/go/buildx/

Sending build context to Docker daemon  72.19kB
Step 1/5 : FROM python:3.7
3.7: Pulling from library/python
167b8a53ca45: Pull complete
b47a222d28fa: Pull complete
debce5f9f3a9: Pull complete
1d7ca7cd2e06: Pull complete
ff3119008f58: Pull complete
c2423a76a32b: Pull complete
e1c98ca4926a: Pull complete
3b62c8e1d79b: Pull complete
Digest: sha256:eedf63967cdb57d8214db38ce21f105003ed4e4d0358f02bedc057341bcf92a0
Status: Downloaded newer image for python:3.7
 ---> 16d93ae3411b
Step 2/5 : WORKDIR /app
 ---> Running in 11e205bf50ca
 ---> Removed intermediate container 11e205bf50ca
 ---> 13b05565215f
Step 3/5 : COPY . .
 ---> 97a96eaf55bf
Step 4/5 : RUN pip install -r requirements.txt
 ---> Running in 5a4e0805dc45
Collecting flask==2.2.2
  Downloading Flask-2.2.2-py3-none-any.whl (101 kB)
     ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 101.5/101.5 kB 5.5 MB/s eta 0:00:00
Collecting Werkzeug==2.2.2
  Downloading Werkzeug-2.2.2-py3-none-any.whl (232 kB)
     ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 232.7/232.7 kB 24.0 MB/s eta 0:00:00
Collecting click>=8.0
  Downloading click-8.1.8-py3-none-any.whl (98 kB)
     ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 98.2/98.2 kB 18.3 MB/s eta 0:00:00
Collecting itsdangerous>=2.0
  Downloading itsdangerous-2.1.2-py3-none-any.whl (15 kB)
Collecting Jinja2>=3.0
  Downloading jinja2-3.1.6-py3-none-any.whl (134 kB)
     ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 134.9/134.9 kB 29.9 MB/s eta 0:00:00
Collecting importlib-metadata>=3.6.0
  Downloading importlib_metadata-6.7.0-py3-none-any.whl (22 kB)
Collecting MarkupSafe>=2.1.1
  Downloading MarkupSafe-2.1.5-cp37-cp37m-manylinux_2_17_x86_64.manylinux2014_x86_64.whl (25 kB)
Collecting typing-extensions>=3.6.4
  Downloading typing_extensions-4.7.1-py3-none-any.whl (33 kB)
Collecting zipp>=0.5
  Downloading zipp-3.15.0-py3-none-any.whl (6.8 kB)
Installing collected packages: zipp, typing-extensions, MarkupSafe, itsdangerous, Werkzeug, Jinja2, importlib-metadata, click, flask
Successfully installed Jinja2-3.1.6 MarkupSafe-2.1.5 Werkzeug-2.2.2 click-8.1.8 flask-2.2.2 importlib-metadata-6.7.0 itsdangerous-2.1.2 typing-extensions-4.7.1 zipp-3.15.0
WARNING: Running pip as the 'root' user can result in broken permissions and conflicting behaviour with the system package manager. It is recommended to use a virtual environment instead: https://pip.pypa.io/warnings/venv

[notice] A new release of pip is available: 23.0.1 -> 24.0
[notice] To update, run: pip install --upgrade pip
 ---> Removed intermediate container 5a4e0805dc45
 ---> 658803d48c4d
Step 5/5 : ENTRYPOINT ["python","run.py"]
 ---> Running in 3e721412dae6
 ---> Removed intermediate container 3e721412dae6
 ---> 9292f720fa42
Successfully built 9292f720fa42
Successfully tagged flask-app:latest
ubuntu@ip-172-31-22-77:~/projects/flask-app-ecs$ docker run -p 80:80 flask-app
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
^C^Cubuntu@ip-172-31-22-77:~/projects/flask-app-ecs$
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
ubuntu@ip-172-31-22-77:~/projects/flask-app-ecs$ docker stop f37607d23986
f37607d23986
ubuntu@ip-172-31-22-77:~/projects/flask-app-ecs$ docker ps
CONTAINER ID   IMAGE     COMMAND   CREATED   STATUS    PORTS     NAMES
ubuntu@ip-172-31-22-77:~/projects/flask-app-ecs$ docker start f37607d23986
f37607d23986
ubuntu@ip-172-31-22-77:~/projects/flask-app-ecs$ docker ps
CONTAINER ID   IMAGE       COMMAND           CREATED          STATUS         PORTS                               NAMES
f37607d23986   flask-app   "python run.py"   12 minutes ago   Up 3 seconds   0.0.0.0:80->80/tcp, :::80->80/tcp   loving_yonath
ubuntu@ip-172-31-22-77:~/projects/flask-app-ecs$ docker stop f37607d23986
f37607d23986
ubuntu@ip-172-31-22-77:~/projects/flask-app-ecs$ client_loop: send disconnect: Connection reset

B:\Lecture's\AWS\pems>
```