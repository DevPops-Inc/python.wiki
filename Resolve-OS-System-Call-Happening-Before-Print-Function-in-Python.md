•	The following resolution is for if the `os.system()` call happens before the `print()` function when the code explicits has the `print()` function call before the `os.system()` call.  
•	
![image](https://user-images.githubusercontent.com/66754143/211201797-0478d5fc-eb87-4315-a57c-b4f156cf3f00.png)


•	Click on the right of the `print()` function before the `os.system()` call and type `; sys.stdout.flush()` to flush `stdout` before the `os.system()` call.  
•	
![image](https://user-images.githubusercontent.com/66754143/211201803-db865f4d-ccad-42bc-8a0f-7fcf12e471d0.png)


•	Run the Python script again and the `os.system()` call will happen after the `print()` function this time around.  
•	
![image](https://user-images.githubusercontent.com/66754143/211201810-ae8118c1-1e38-4746-9506-e3fd68c406b6.png)

