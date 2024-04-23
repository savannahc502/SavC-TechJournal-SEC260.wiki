# Introduction 
Installing MySQL on an Apache PHP Server (LAMP Stack). This will be done on our Rocky Web Server. 

***
# Install MySQL
```
yum install php php-mysqlnd
yum install mariadb-server mariadb
systemctl start mariadb
systemctl enable mariadb.service
mysql_secure_installation
sudo systemctl restart httpd.service
```

***
# Test PHP processing on Apache
```
sudo vi /var/www/html/info.php
```

In that new file:
```
<?php
phpinfo();
?>
```

Verify that PHP is working: 

![image](https://github.com/savannahc502/SavC-TechJournal-SEC260/assets/113316987/ff95ee9c-ef96-433b-9056-8a203b31b0df)

![image](https://github.com/savannahc502/SavC-TechJournal-SEC260/assets/113316987/446d6c70-95d7-4f6a-9ad5-4ee60b16da5e)

***