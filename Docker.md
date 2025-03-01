Docker Installation

1️⃣ Ensure WSL is Installed and Running  
wsl --status  
wsl --install  
wsl --shutdown  

2️⃣ Check Installed Distributions  
wsl --list --verbose
wsl --install -d Ubuntu

3️⃣ Ensure WSL 2 is the Default  
wsl --set-default-version 2




Docker Commands :- 

1. docker run -it <image_name>
2. docker exec <container> <command>
3. docker images 
4. docker images ls
5. docker container ls
6. docker run -it -p portno.:portno. [Image_name]mailhog/mailhog