# Pre-Lab Procedure: 

If you completed the [Virtual Host Lab](https://github.com/savannahc502/SavC-TechJournal-SEC260/wiki/Apache---Virtual-Host-Class-Activity) first, you'll have to back into the configuration (conf.d) files for ciak.com and savannah.com and change the port numbers so that your browser goes to your desired pages and not the virtual hosts when you type in the Web Server IP address. I used a placed holder of 8008 instead of the 80 port: 

![image](https://github.com/savannahc502/SavC-TechJournal-SEC260/assets/113316987/a01b9506-6e74-413a-a5d7-631ba9d2401e)

# Lab Procedure 

The current form1.php file from previous labs should look like this: 

![image](https://github.com/savannahc502/SavC-TechJournal-SEC260/assets/113316987/1c7a4739-d17d-47c2-be6f-98ce29a7d98a)

Utilize the form1.php from previous contents on the Rocky Web Server by adding the JavaScript verification on fname field:

![image](https://github.com/savannahc502/SavC-TechJournal-SEC260/assets/113316987/6d483d78-13ce-4d54-adac-cd05d819c6f8)
* `sudo systemctl restart httpd`

![image](https://github.com/savannahc502/SavC-TechJournal-SEC260/assets/113316987/61ca26d1-7f23-46e1-b3bc-bfb62af836b5)
* Try to enter first name as a less than 6 character string from Kali web browser

***
## Deliverable 1: Character warning

![image](https://github.com/savannahc502/SavC-TechJournal-SEC260/assets/113316987/26b0af0b-3bcb-4c4c-9c2a-9c0a025208d9)

***
## Deliverable 2: Browser Inspection

With the warning up: 
* Right click on your web browser and click "Inspect" (web developer tools if on FirFox) 
* Find the script from the html page part of the code:

![image](https://github.com/savannahc502/SavC-TechJournal-SEC260/assets/113316987/ac0b5346-99ba-4517-8a59-c432cd8b2531)

***
# Lab Procedure Burpsuite 
* Start burp application and burp web browser
  - Once it loads: Temporary project -> next, Start burp (basically the defaults)
  - Go to Proxy tab and click on "Open browser" (You might have to enter the default password of the VM)
* Navigate to your form
* Once you see the form, before submitting, make sure that the Intercept is on:

![image](https://github.com/savannahc502/SavC-TechJournal-SEC260/assets/113316987/ad2c653a-25eb-4e5a-a1f3-1010ab4242c4)

Once that's all set: 
* Fill the First Name with a value that is more than 5 characters and Submit
* Find the fname value section captured in Burp and change it to a string that is less than 5 characters:

![image](https://github.com/savannahc502/SavC-TechJournal-SEC260/assets/113316987/e6116131-1eaa-4433-a229-15e4a6107332)

Click Forward and observe the web page in burp browser. Should be similar to this:

![image](https://github.com/savannahc502/SavC-TechJournal-SEC260/assets/113316987/e9c46f90-7380-4a14-a6ed-dfe52f36559c)
* Despite a script to prevent first names shorter than six characters, Burpsuite was able to bypass the rule. 

***
# Troubleshooting 
"When I attempted to forward the Burp Request to the browser it didn't work as it was suppose to. To fix this I found that my form1action.php form was incorrect and was using POST instead of GET. So I changed this in the file and it worked." @Hsanokklis

![image](https://github.com/savannahc502/SavC-TechJournal-SEC260/assets/113316987/94e23694-f192-4f1e-84a2-d9da4b2f7d31)

***
# Adding Server Side Validation 

Edit the form1action.php with the following content:

![image](https://github.com/savannahc502/SavC-TechJournal-SEC260/assets/113316987/792225f6-46af-489c-8650-8f4e1ba1661b)
* `sudo systemctl restart httpd`

***
Now redo the Burpsuite steps in the previous section of this lab with the interception edit, and you should get something similar: 

![image](https://github.com/savannahc502/SavC-TechJournal-SEC260/assets/113316987/a921f191-94a3-42c1-bf72-51b97a893e6f)

