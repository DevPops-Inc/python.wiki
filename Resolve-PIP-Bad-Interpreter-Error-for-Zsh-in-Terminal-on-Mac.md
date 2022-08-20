•	The following resolution is for if you receive a bad interpreter error when running PIP in Zsh.  
•	
![image](https://user-images.githubusercontent.com/66754143/185751092-6f7b7f5e-565f-4598-a6fc-1b8d2ff8fdd3.png)


•	Type `which pip` and press “return” key to get location of PIP application.  
•	
![image](https://user-images.githubusercontent.com/66754143/185751096-81bc60d1-4f66-4fad-a0ea-acee3f201a8c.png)


•	Type `ls /usr/local/opt/python@< latest version >` and press “return” key to get the latest version of PIP.  
•	
![image](https://user-images.githubusercontent.com/66754143/185751099-c96a6db1-6800-4ad9-901e-f9db92c8138b.png)


•	Type `rm -r < PIP path >` and press “return” key to delete PIP application.  
•	
![image](https://user-images.githubusercontent.com/66754143/185751100-79723d55-222a-4fec-9462-89207fc05176.png)


•	Type `ln -s /usr/local/opt/python@< latest version >/bin/pip3 < PIP path >` and press “return” key create a symbolic link for PIP to latest version.  
•	
![image](https://user-images.githubusercontent.com/66754143/185751106-5f31c6c7-3e71-4d03-acd4-62a9b423f5c7.png)


•	Type `pip` and press “return” key to error won’t appear this time.  
•	
![image](https://user-images.githubusercontent.com/66754143/185751112-1bc03984-a545-43e7-ac10-920591947f83.png)

