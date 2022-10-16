•	The following resolution is for if you receive no module named PIP error when running the `pip --version` command.  
•	
![image](https://user-images.githubusercontent.com/66754143/196057880-c3b5fa07-38fa-4fa5-b2c5-136ff9ccde70.png)


•	Type `pip3 --version` and press the “return” key to sanity check that PIP3 is installed.  
•	
![image](https://user-images.githubusercontent.com/66754143/196057882-65ac5936-cc0b-4686-8181-3d90fd8527be.png)


•	If PIP3 is installed, then type `ls -s /usr/local/bin/pip3 /usr/local/bin/pi`p and press the “return” key to create a symbolic link between PIP3 and PIP.  
•	
![image](https://user-images.githubusercontent.com/66754143/196057889-34cb9a1e-764e-4318-8b5f-857033419531.png)


•	If there already is a symbolic link between PIP3 and PIP, then type `rm /usr/local/bin/pip` and press the “return” key to delete it.  
•	
![image](https://user-images.githubusercontent.com/66754143/196057906-1320fd23-53b0-443b-88d0-2650d6309394.png)



•	Press the up arrow key twice to recall `ls -s /usr/local/bin/pip3 /usr/local/bin/pip` and press the “return” key to create a symbolic link between PIP3 and PIP.  
•	
![image](https://user-images.githubusercontent.com/66754143/196057910-2906c0ec-fb33-42ab-b90d-c10082083714.png)


•	Type `pip --version` and press the “return” key and it will give you the PIP version this time without the no module error.  
•	
![image](https://user-images.githubusercontent.com/66754143/196057913-2c7b1095-f80a-47c9-84bc-9d4e3f3ff0de.png)

