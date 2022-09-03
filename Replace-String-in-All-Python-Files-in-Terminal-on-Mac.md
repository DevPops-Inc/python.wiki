•	Type `cd < directory >` and press “return” key to change directory to where your Python files are located.  
•	

•	Type `ls` and press “return” key to list the contents of the directory.  
•	
![image](https://user-images.githubusercontent.com/66754143/188273404-3361bf38-c5ff-4b0f-8cac-34a8bb5fc6ea.png)


•	Type `open < Python file >.py` and press “return” key to open a Python file in the default code editor.  
•	
![image](https://user-images.githubusercontent.com/66754143/188273406-cc741b41-0ec6-4ffa-ad5b-aa6aa2069a7e.png)


•	Find the string that you wish to replace.  
•	
![image](https://user-images.githubusercontent.com/66754143/188273410-bb945c0a-4f4f-4015-96b6-4dafd0cfbd76.png)


•	Type `find . -name ‘*.py’ -print0 | xargs -0 sed -I “” ‘s/< old string >/< new string >/g’` (I used double quotes in the example because my strings contained single quotes) and press “return” key to replace a string in all Python files in the directory.  
•	
![image](https://user-images.githubusercontent.com/66754143/188273415-f2fc64aa-a263-4ddb-b0e5-47898909116f.png)


•	You’ll see that the string has been replaced in your code editor.  
•	
![image](https://user-images.githubusercontent.com/66754143/188273418-6a8988a3-6c21-4f58-b087-216418a55466.png)

