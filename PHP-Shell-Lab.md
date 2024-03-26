# Pre-Lab Setup
If mod_security was enabled/installed before this lab, make sure to disable it before proceeding. 

![image](https://github.com/savannahc502/SavC-TechJournal-SEC260/assets/113316987/6b8a59bb-ee1d-4a61-a340-c8db10f6cc39)
* * Go to `/etc/httpd/conf.d` and comment out the above lines in `mod_security.conf`
* `sudo systemctl restart httpd` 

The test XSS attack via URL should now work: 

![image](https://github.com/savannahc502/SavC-TechJournal-SEC260/assets/113316987/ab7e8854-29aa-4ad7-b30c-6da8bf61483b)

***
# Installing PHP
```
yum install php php-common php-cli php-curl
php -v
systemctl restart httpd
```

Create a basic php file and access it from the web browser (changing index.html to index.php via the `mv` command): 

![image](https://github.com/savannahc502/SavC-TechJournal-SEC260/assets/113316987/b4daee56-5de1-451a-84e7-d0313a7750ef)

![image](https://github.com/savannahc502/SavC-TechJournal-SEC260/assets/113316987/f973e980-715e-4f05-a22f-4723314e8848)

***
# PHP Shell
We previously practiced using GET parameters with PHP in [this lab](https://github.com/savannahc502/SavC-TechJournal-SEC260/wiki/GET-%26-POST-Capture-Lab). In PHP, system() function will run system commands within the ( ) e.g.


Create a PHP file and see if you can execute "cat /etc/passwd" through your php file. Remember - you can't send "spaces" through a URL, so need to use %encoding. Then, try other commands. 

