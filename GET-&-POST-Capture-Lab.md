# Lab Setup with new HTML/PHP Pages: 

![image](https://github.com/savannahc502/SavC-TechJournal-SEC260/assets/113316987/9111663c-27d7-42f5-9457-7dcbdd13ff06)
* Create this page in the indicated directory

![image](https://github.com/savannahc502/SavC-TechJournal-SEC260/assets/113316987/9a02367f-f2d8-4337-bad2-b2714d6d8ec3)
* The result of that page in a web browser is above 
* Make sure the form1action,php is edited to `form1action.php`

![image](https://github.com/savannahc502/SavC-TechJournal-SEC260/assets/113316987/eaea30dd-6fda-43d3-acb7-0a1a278e3d68)
* Create this file in the same directory 

*** 
# Burpsuite in Kali GET

![image](https://github.com/savannahc502/SavC-TechJournal-SEC260/assets/113316987/30dd28bc-6a26-41a9-a966-466905bb03bf)
* Once it loads: Temporary project -> next, Start burp (basically the defaults) 
* Go to Proxy tab and click on "Open browser" (You might have to enter the default password of the VM)

![image](https://github.com/savannahc502/SavC-TechJournal-SEC260/assets/113316987/382a571e-606d-4120-8d77-acc46b8c2359)
* Fill and submit the form

![image](https://github.com/savannahc502/SavC-TechJournal-SEC260/assets/113316987/0bccd748-1581-4d7d-b419-53ad9cd4d6db)
* This should be the submit result
* Go back to burp application and find the packet that have your name and last name submitted as GET request.

![image](https://github.com/savannahc502/SavC-TechJournal-SEC260/assets/113316987/2099d56e-d934-4804-a6b6-159e61b5fd7b)
* Screenshot of browser's GET request with the parameters shown in burp application

![image](https://github.com/savannahc502/SavC-TechJournal-SEC260/assets/113316987/44cd59ba-0d19-4df6-a436-b0fd23ada27c)
* Screenshot of server's response

***
# Burpsuite in Kali POST 

