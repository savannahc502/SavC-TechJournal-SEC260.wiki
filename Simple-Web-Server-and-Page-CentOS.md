CentOS Machine IP Address: 10.0.17.50/24 
- Check with `ip addr`

Set-Up Apache/HTTPD
- yum install -y httpd 
- firewall-cmd --permanent --add-port=80/tcp
- firewall-cmd --reload
- firewall-cmd --query-port=80/tcp 
- systemctl start httpd
- systemctl enable httpd
- systemctl status httpd

Testing your server:

![image](https://github.com/savannahc502/SavC-TechJournal-SEC260/assets/113316987/f3d93fa5-1287-4f25-8dee-3bc5fa806b8c)
- `curl "http://10.0.17.50" | grep "Test Page"`

![image](https://github.com/savannahc502/SavC-TechJournal-SEC260/assets/113316987/478b61ec-0fd5-4f3c-9604-b73a2a6eb204)
- Navigating to http://10.0.17.50

***
Adding New Pages: 
- `cd /var/www/html`
- `vi index.html`

Put in the following html script: 

![image](https://github.com/savannahc502/SavC-TechJournal-SEC260/assets/113316987/b4437a1c-037d-465b-bbd4-0cea06990355)

Output in browser will be:

![image](https://github.com/savannahc502/SavC-TechJournal-SEC260/assets/113316987/2065270e-0ee0-400c-85d7-2a33b351a284)

***
Adding PHP
- Install: `yum install php php-common php-cli php-curl`
- Test: `php -v`
- `systemctl restart httpd`
- `systemctl status httpd`

Edit index.html with the following content:

![image](https://github.com/savannahc502/SavC-TechJournal-SEC260/assets/113316987/e34b4296-2cfb-444b-ba33-f908983e92c3)
- Changing the extension: `mv index.html index.php`

Browser Navigation result: 

![image](https://github.com/savannahc502/SavC-TechJournal-SEC260/assets/113316987/2d3e69f2-4671-47cc-998d-64ff77936a12)


***
Use https://www.w3schools.com/html/ to do more custom tags

![image](https://github.com/savannahc502/SavC-TechJournal-SEC260/assets/113316987/a6fe590c-b874-4936-a1e6-21808ae70360)
