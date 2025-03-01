### Deploy FastAPI on AWS 
```
create main.py 
create venv name(env)
pip install -r requirement.txt
```

Link to 
AWS Steps:    
create instance   
ubuntu image  
key_pair:   
> select create key_pair  
> name fastapi and download the .pem file    

Security Groups  

   ![image](https://github.com/user-attachments/assets/40b3ed83-7c05-4e6f-8ac7-ff03f9df9caf)

Launch instance 

Click on connect -> select ssh client  
![image](https://github.com/user-attachments/assets/3e944b22-629a-4d09-b91c-9e80d7589c21)  

✅ Steps to Connect to AWS EC2 Using PowerShell on Windows 10  
#### Move Your .pem Key to a Secure Location
Move your key to your user directory (optional but recommended).  
![image](https://github.com/user-attachments/assets/7baa659e-a0d3-47cc-aed8-178b4b72add3)  
 
#### Set Correct File Permissions for the Key
Windows doesn’t support chmod 400, but you can restrict access using:  
![image](https://github.com/user-attachments/assets/19af2f3c-b026-4bc3-a56c-43a917edd71b)  

#### Connect to the EC2 Instance
Replace Public-DNS with your actual AWS instance address. 

![image](https://github.com/user-attachments/assets/4ab3e6b0-1b3e-44e4-99fa-d380e2dd1d6f)

Now verify with the ip address  
![image](https://github.com/user-attachments/assets/5310c8ba-fcd5-4a41-9625-4f8e58c66296)


Now you can start using power shell with commands given 

ubuntu@ip-172-31-90-199:~$ sudo apt-get update

```
server {
        listen 80;
        server_name 52.90.78.51;
        location / {
                  proxy_pass http://127.0.0.1:8000;

                   }
 }
```

#### Clone code from Github to EC2 server in nginx

![image](https://github.com/user-attachments/assets/ee7fd952-c765-4f41-9af7-847229f6363b)
  
 


 





 

